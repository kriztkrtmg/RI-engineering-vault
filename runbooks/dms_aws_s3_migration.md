---
title: DMS AWS S3 Migration — hobnob-dms (266412671681 → 108362741642)
type: runbook
status: draft
created: 2026-05-05
tags: [aws, s3, migration, runbook, dms]
---

# DMS AWS S3 Migration — `hobnob-dms`

> **Status:** Draft — not yet executed. Saved for reference.
> Source plan: `~/.claude/plans/i-want-to-copy-swift-sifakis.md`

## Context

Migrate the contents of `s3://hobnob-dms` from AWS account `266412671681` to a
new bucket in account `108362741642` in region `us-east-1`. Outcome: a new
bucket in the destination account holding **every object and every prior
version** from the source, with **tags**, **storage class**, and (re-encrypted)
**SSE** preserved. This is a one-time migration — source remains untouched
during the copy and consumers cut over to the new bucket name afterwards.

### Decisions confirmed with user

- **Dest bucket name:** new (proposed `hobnob-dms-prod`) — not `hobnob-dms`.
  Avoids global-namespace collision and lets old + new coexist for cutover.
- **Mode:** one-time copy (no ongoing replication after cutover).
- **Preserve:** all object versions, tags, storage class; re-encrypt with a
  dest-account KMS key.
- **Credentials:** profiles available for both accounts.

### Tool choice — why not `aws s3 sync`

`aws s3 sync` only copies current versions. Because all historical versions
must be preserved, the right primitive is **S3 Batch Replication**: a one-shot
AWS-managed job that walks an existing replication rule across pre-existing
objects (and their non-current versions), respecting ownership translation,
tag replication, and KMS re-encryption. After the job finishes the replication
rule can be removed — the migration ends one-time.

If version history is later deemed unnecessary, plain `aws s3 sync` is a
much simpler alternative.

---

## Approach — S3 Batch Replication (one-time)

```
[source bucket (266…)]
    │  has versioning + replication rule
    ▼
[Batch Replication job] ──► [dest bucket (108…)]
    │  walks existing                   │  versioning on
    │  objects+versions                 │  SSE-KMS w/ dest key
    └─ uses replication                 │  ownership = dest
       IAM role in source               │  tags replicated
                                        ▼
                                    consumers cut over
                                    rule removed when done
```

Source remains writable during migration. Cutover is a consumer-side change
(point readers/writers at the new bucket), not a name swap.

---

## Pre-flight (read-only discovery)

Run **before** any mutations. Replace `<src-profile>` / `<dst-profile>` with
the profile names for accounts `266412671681` and `108362741642`.

```bash
# 1. Identity sanity — confirm profile → account mapping
aws sts get-caller-identity --profile <src-profile>   # expect 266412671681
aws sts get-caller-identity --profile <dst-profile>   # expect 108362741642

# 2. Source bucket — region, versioning, encryption, existing replication
aws s3api get-bucket-location  --bucket hobnob-dms --profile <src-profile>
aws s3api get-bucket-versioning --bucket hobnob-dms --profile <src-profile>
aws s3api get-bucket-encryption --bucket hobnob-dms --profile <src-profile>
aws s3api get-bucket-replication --bucket hobnob-dms --profile <src-profile> 2>&1 | head -20
aws s3api get-bucket-lifecycle-configuration --bucket hobnob-dms --profile <src-profile> 2>&1 | head -40
aws s3api get-bucket-tagging --bucket hobnob-dms --profile <src-profile> 2>&1 | head -20
aws s3api get-bucket-ownership-controls --bucket hobnob-dms --profile <src-profile> 2>&1 | head -10

# 3. Object volume — drives cost/duration estimate
aws s3 ls s3://hobnob-dms --recursive --summarize --profile <src-profile> | tail -3
# version count (informational — may take a while):
aws s3api list-object-versions --bucket hobnob-dms --profile <src-profile> \
  --query 'length(Versions)' --output text

# 4. Dest bucket name available in 108362741642 / us-east-1
aws s3api head-bucket --bucket hobnob-dms-prod --profile <dst-profile> 2>&1 | head -2
```

**Hard requirement check:** if source bucket versioning is `Suspended` or
unset, *historical versions do not exist* — only the current state can be
copied. Confirm `Status: Enabled` before proceeding. If versioning is off,
plain `aws s3 sync` becomes the simpler plan.

**Region check:** if source bucket is **not** in `us-east-1`, this becomes
cross-region; replication still works but inter-region data-transfer charges
apply.

---

## Execution steps

### Step 1 — Create destination KMS key (account 108362741642)

```bash
aws kms create-key \
  --profile <dst-profile> --region us-east-1 \
  --description "SSE-KMS key for hobnob-dms-prod (migrated from 266412671681)" \
  --key-usage ENCRYPT_DECRYPT
# capture the resulting KeyId / Arn → $DST_KMS_KEY_ARN

aws kms create-alias \
  --profile <dst-profile> --region us-east-1 \
  --alias-name alias/hobnob-dms-prod \
  --target-key-id <KeyId>
```

Then attach a **key policy** allowing the source-account replication role
(created in Step 3) to call `kms:Encrypt`, `kms:GenerateDataKey`, and
`kms:DescribeKey`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "EnableRoot",
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::108362741642:root" },
      "Action": "kms:*",
      "Resource": "*"
    },
    {
      "Sid": "AllowSourceReplicationRole",
      "Effect": "Allow",
      "Principal": { "AWS": "arn:aws:iam::266412671681:role/hobnob-dms-replication-role" },
      "Action": [ "kms:Encrypt", "kms:GenerateDataKey", "kms:DescribeKey" ],
      "Resource": "*"
    }
  ]
}
```

### Step 2 — Create destination bucket (account 108362741642)

```bash
aws s3api create-bucket \
  --bucket hobnob-dms-prod \
  --region us-east-1 \
  --profile <dst-profile>
# us-east-1 needs no LocationConstraint flag

aws s3api put-bucket-versioning \
  --bucket hobnob-dms-prod \
  --versioning-configuration Status=Enabled \
  --profile <dst-profile>

aws s3api put-bucket-ownership-controls \
  --bucket hobnob-dms-prod \
  --ownership-controls 'Rules=[{ObjectOwnership=BucketOwnerEnforced}]' \
  --profile <dst-profile>

aws s3api put-public-access-block \
  --bucket hobnob-dms-prod \
  --public-access-block-configuration \
    "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true" \
  --profile <dst-profile>

aws s3api put-bucket-encryption \
  --bucket hobnob-dms-prod \
  --server-side-encryption-configuration "{\"Rules\":[{\"ApplyServerSideEncryptionByDefault\":{\"SSEAlgorithm\":\"aws:kms\",\"KMSMasterKeyID\":\"$DST_KMS_KEY_ARN\"},\"BucketKeyEnabled\":true}]}" \
  --profile <dst-profile>
```

### Step 3 — Source-side IAM role + trust (account 266412671681)

Create `hobnob-dms-replication-role` with trust policy for `s3.amazonaws.com`
and `batchoperations.s3.amazonaws.com`. Permissions policy needs:

- On source bucket: `s3:GetReplicationConfiguration`, `s3:ListBucket`,
  `s3:ListBucketVersions`, `s3:GetObjectVersion*`, `s3:GetObjectVersionTagging`,
  `s3:GetObjectVersionForReplication`, `s3:GetObjectVersionAcl`.
- On dest bucket: `s3:ReplicateObject`, `s3:ReplicateDelete`,
  `s3:ReplicateTags`, `s3:ObjectOwnerOverrideToBucketOwner`.
- KMS: `kms:Decrypt` on source key (if any), `kms:Encrypt` /
  `kms:GenerateDataKey` / `kms:DescribeKey` on `$DST_KMS_KEY_ARN`.
- For the Batch Operations job runner: `s3:InitiateReplication` on source
  bucket and `s3:PutObject` on a manifests/reports bucket.

### Step 4 — Bucket policy on destination (account 108362741642)

Allow the source-account replication role to write objects and override
ownership:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "AWS": "arn:aws:iam::266412671681:role/hobnob-dms-replication-role" },
    "Action": [
      "s3:ReplicateObject",
      "s3:ReplicateDelete",
      "s3:ReplicateTags",
      "s3:ObjectOwnerOverrideToBucketOwner"
    ],
    "Resource": "arn:aws:s3:::hobnob-dms-prod/*"
  }]
}
```

### Step 5 — Replication configuration on source (account 266412671681)

`aws s3api put-bucket-replication --bucket hobnob-dms` with:

```json
{
  "Role": "arn:aws:iam::266412671681:role/hobnob-dms-replication-role",
  "Rules": [{
    "ID": "migrate-to-108362741642",
    "Priority": 1,
    "Status": "Enabled",
    "Filter": {},
    "DeleteMarkerReplication": { "Status": "Enabled" },
    "Destination": {
      "Bucket": "arn:aws:s3:::hobnob-dms-prod",
      "Account": "108362741642",
      "AccessControlTranslation": { "Owner": "Destination" },
      "EncryptionConfiguration": { "ReplicaKmsKeyID": "$DST_KMS_KEY_ARN" },
      "Metrics": { "Status": "Enabled", "EventThreshold": { "Minutes": 15 } }
    },
    "SourceSelectionCriteria": {
      "SseKmsEncryptedObjects": { "Status": "Enabled" }
    }
  }]
}
```

Storage class is **omitted** so dest mirrors source per object. Tags are
replicated by default in V2 replication. If source bucket isn't yet versioned,
enable it here — but historical versions before that point won't exist.

### Step 6 — Run S3 Batch Replication on existing objects

Replication only acts on **new** PUTs after the rule is created. To replicate
**existing** objects + their **historical versions**, fire a Batch Replication
job:

```bash
aws s3control create-job \
  --account-id 266412671681 \
  --profile <src-profile> --region us-east-1 \
  --operation '{"S3ReplicateObject":{}}' \
  --report '{"Bucket":"arn:aws:s3:::hobnob-dms-batch-reports","Format":"Report_CSV_20180820","Enabled":true,"Prefix":"reports/","ReportScope":"AllTasks"}' \
  --manifest-generator '{"S3JobManifestGenerator":{"SourceBucket":"arn:aws:s3:::hobnob-dms","EnableManifestOutput":false,"Filter":{"EligibleForReplication":true,"ObjectReplicationStatuses":["NONE","FAILED"]}}}' \
  --priority 10 \
  --role-arn arn:aws:iam::266412671681:role/hobnob-dms-replication-role \
  --no-confirmation-required \
  --description "One-time migration of hobnob-dms to 108362741642"
```

(Reports bucket `hobnob-dms-batch-reports` must exist in source account, or
substitute one that does.)

Poll job status:

```bash
aws s3control describe-job \
  --account-id 266412671681 --profile <src-profile> --region us-east-1 \
  --job-id <jobId>
```

`ProgressSummary` shows `TotalNumberOfTasks`, succeeded, failed. The CSV
report lists per-object outcomes — fix and rerun any failures with a
narrowed manifest.

### Step 7 — Verify

```bash
# Object count comparison (current versions)
aws s3api list-objects-v2 --bucket hobnob-dms      --profile <src-profile> --query 'length(Contents)'
aws s3api list-objects-v2 --bucket hobnob-dms-prod --profile <dst-profile> --query 'length(Contents)'

# Total version count
aws s3api list-object-versions --bucket hobnob-dms      --profile <src-profile> --query 'length(Versions)'
aws s3api list-object-versions --bucket hobnob-dms-prod --profile <dst-profile> --query 'length(Versions)'

# Total bytes (current versions)
aws s3 ls s3://hobnob-dms      --recursive --summarize --profile <src-profile> | tail -2
aws s3 ls s3://hobnob-dms-prod --recursive --summarize --profile <dst-profile> | tail -2

# Spot-check encryption + tags + storage class on a sample object
aws s3api head-object --bucket hobnob-dms-prod --key <sample-key> --profile <dst-profile>
aws s3api get-object-tagging --bucket hobnob-dms-prod --key <sample-key> --profile <dst-profile>
```

Expect: counts match (allow for tiny in-flight delta if writes continue on
source), every dest object reports `ServerSideEncryption: aws:kms` with
`SSEKMSKeyId == $DST_KMS_KEY_ARN`, sample tags match source.

### Step 8 — Cutover and tear-down

1. Switch consumers (apps, IAM users, IaC, downstream pipelines) to
   `s3://hobnob-dms-prod`. Do this *after* verification in Step 7 passes.
2. Once cutover is confirmed and source is read-idle, **remove** the
   replication configuration to make this truly one-time:
   ```bash
   aws s3api delete-bucket-replication --bucket hobnob-dms --profile <src-profile>
   ```
3. The replication IAM role and the dest bucket policy can stay or be cleaned
   up — they're harmless once the rule is gone.
4. Decide separately whether to delete `s3://hobnob-dms` itself. **Do not**
   delete in this plan — that's a separate explicit decision.

---

## Caveats — things replication does NOT carry over

These need manual recreation on the dest bucket if they exist on source:

- Lifecycle rules (transitions, expirations)
- Logging configuration (server access logs)
- CORS configuration
- Bucket-level tags (object tags ARE replicated; bucket tags are not)
- Notifications (SNS/SQS/Lambda triggers)
- Object Lock / legal holds — replication preserves the *object* but legal
  holds and retention configs need separate setup
- Public access policies

Pull these from the pre-flight queries and reapply where needed.

## Cost note

- **Same-region (us-east-1 → us-east-1):** no inter-region transfer fee.
- **Cross-region** (if source ≠ us-east-1): ~$0.02/GB outbound from source.
- **Replication PUTs:** standard S3 PUT cost (~$0.005 / 1k requests).
- **Batch Replication job:** $0.25 / million objects (job fee) + the PUT cost
  per object.
- **KMS:** `kms:GenerateDataKey` / `kms:Encrypt` calls, ~$0.03 / 10k.
- Estimate after pre-flight reveals object count and total size.

---

## Critical artifacts

- New: dest bucket `s3://hobnob-dms-prod` in 108362741642
- New: KMS key + alias `alias/hobnob-dms-prod` in 108362741642
- New: IAM role `hobnob-dms-replication-role` in 266412671681
- New (temporary): replication configuration on source bucket — removed in
  Step 8 once migration is verified
- Modified: bucket policy on `hobnob-dms-prod` (allows source replication role)

## Verification end-to-end

The Step 7 commands are the verification: object counts, version counts,
total bytes, and spot-checked encryption + tags + storage class on a sample.

Pass criteria:
- counts match (within in-flight delta)
- every dest object encrypted with `$DST_KMS_KEY_ARN`
- sample tags and storage class match source
