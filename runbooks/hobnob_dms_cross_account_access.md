---
title: hobnob-dms — Grant cross-account read/write to agencyheight-production-ecs-task-role
type: runbook
status: ready
created: 2026-05-05
tags: [aws, s3, iam, bucket-policy, cross-account]
---

# hobnob-dms — bucket-wide read/write for `agencyheight-production-ecs-task-role`

## Context

Services hosted in AWS account `108362741642` (us-east-1, prod) — specifically
the prod ECS task role `agencyheight-production-ecs-task-role` — need to
**upload and download files across the entire `s3://hobnob-dms` bucket**
in account `266412671681`.

Today the bucket policy already grants this role access, but only to the
`qr-codes/*` prefix. This change extends the grant to the whole bucket
(read + write, no delete), without disturbing the existing public-read
behavior on `qr-codes/*`.

### Source bucket facts (verified read-only via `ri-prod-parakram` on 2026-05-05)

- Region: us-east-1
- Versioning: Enabled
- Encryption: SSE-S3 / AES256 (not KMS — no key policy work needed)
- Ownership controls: `BucketOwnerPreferred` (ACLs still legal)
- Public Access Block: **all four flags off** (pre-existing; out of scope
  for this change but worth flagging — there is a public-read statement on
  `qr-codes/*`).

### Decisions

| Field | Value |
|---|---|
| Source profile | `ri-prod-parakram` (account 266412671681) |
| Source bucket | `s3://hobnob-dms` |
| Dest principal | `arn:aws:iam::108362741642:role/agencyheight-production-ecs-task-role` |
| Permissions | Read + Write, **no Delete** (Get/Put/PutObjectAcl/ListBucket) |
| Scope | Whole bucket (`hobnob-dms/*` for objects, `hobnob-dms` for List) |
| Ownership-on-upload Condition | **Not applied** in this change. Dest team will set `x-amz-acl: bucket-owner-full-control` in the upload/download service refactor; Condition can be added in a follow-up after the refactor ships. |
| Existing `qr-codes/*` role statement | Slimmed to just `s3:DeleteObject` (the only action the new bucket-wide statement doesn't already cover). |
| Existing `PublicReadQrCodes` statement | Untouched. |

### Out of scope (deliberately)

- Multipart upload error-cleanup actions (`s3:AbortMultipartUpload`,
  `s3:ListBucketMultipartUploads`) — not in the agreed permission set.
  Note for the refactor: if the service relies on cleanup of failed
  multipart uploads, these need adding.
- Re-tightening Public Access Block on the bucket.
- Switching ownership controls to `BucketOwnerEnforced` (would break the
  retained `s3:PutObjectAcl` semantics).

---

## Final policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowAgencyheightQrCodesDelete",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::108362741642:role/agencyheight-production-ecs-task-role"
      },
      "Action": "s3:DeleteObject",
      "Resource": "arn:aws:s3:::hobnob-dms/qr-codes/*"
    },
    {
      "Sid": "PublicReadQrCodes",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::hobnob-dms/qr-codes/*"
    },
    {
      "Sid": "AllowAgencyheightProdReadWriteBucketWide",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::108362741642:role/agencyheight-production-ecs-task-role"
      },
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:PutObjectAcl"
      ],
      "Resource": "arn:aws:s3:::hobnob-dms/*"
    },
    {
      "Sid": "AllowAgencyheightProdListBucket",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::108362741642:role/agencyheight-production-ecs-task-role"
      },
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::hobnob-dms"
    }
  ]
}
```

### Diff vs. current policy

| Statement | Status | Why |
|---|---|---|
| `AllowAgencyheightPlatformQrUploads` (existing) | **Replaced** by `AllowAgencyheightQrCodesDelete` | Get/Put/PutObjectAcl now covered by bucket-wide statement; only `DeleteObject` was unique to `qr-codes/*` and is preserved. |
| `PublicReadQrCodes` (existing) | **Unchanged** | Different principal (`*`); orthogonal to this change. |
| `AllowAgencyheightProdReadWriteBucketWide` | **New** | Bucket-wide Get/Put/PutObjectAcl for the prod ECS role. |
| `AllowAgencyheightProdListBucket` | **New** | Bucket-level `ListBucket` (needed for prefix listings, HEAD pre-flights). |

Net effect for `agencyheight-production-ecs-task-role`:
- **Gains:** Read + Write on the entire bucket (was: only `qr-codes/*`).
- **Retains:** Delete on `qr-codes/*`.
- **Does not gain:** Delete outside `qr-codes/*`.

---

## Apply

The IAM user `ri.parakram.prod` in `266412671681` has bucket-policy admin
on `hobnob-dms` (verified — `get-bucket-policy` succeeded with this profile).

```bash
# 1. Stage policy locally
cat > /tmp/hobnob-dms-bucket-policy.json <<'EOF'
{ ...the JSON above... }
EOF

# 2. Apply
aws s3api put-bucket-policy \
  --bucket hobnob-dms \
  --profile ri-prod-parakram \
  --policy file:///tmp/hobnob-dms-bucket-policy.json

# 3. Verify
aws s3api get-bucket-policy \
  --bucket hobnob-dms \
  --profile ri-prod-parakram \
  --output text \
  --query Policy | jq .
```

## Verification

End-to-end check from the dest side (run by someone with credentials in
`108362741642` who can assume `agencyheight-production-ecs-task-role`):

```bash
# List the whole bucket — should succeed where it previously didn't
aws s3 ls s3://hobnob-dms/ --profile <dst-profile-or-assumed-role>

# Read an object outside qr-codes/* — should succeed
aws s3 cp s3://hobnob-dms/<some-non-qr-codes-key> /tmp/test-get \
  --profile <dst-profile-or-assumed-role>

# Write an object outside qr-codes/* — should succeed
echo "ping" > /tmp/test-put
aws s3 cp /tmp/test-put s3://hobnob-dms/test/cross-account-access-check \
  --profile <dst-profile-or-assumed-role>

# Delete that object — should FAIL with AccessDenied (delete deliberately not granted)
aws s3 rm s3://hobnob-dms/test/cross-account-access-check \
  --profile <dst-profile-or-assumed-role>
# Then clean up via source profile:
aws s3 rm s3://hobnob-dms/test/cross-account-access-check \
  --profile ri-prod-parakram

# Delete inside qr-codes/* — should still succeed (retained behavior)
aws s3 rm s3://hobnob-dms/qr-codes/<some-test-key> \
  --profile <dst-profile-or-assumed-role>
```

## Rollback

If anything regresses, the previous policy is reproducible from this file
(recorded above as the "current policy" in the diff). To restore:

```bash
cat > /tmp/hobnob-dms-bucket-policy-rollback.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowAgencyheightPlatformQrUploads",
      "Effect": "Allow",
      "Principal": {"AWS": "arn:aws:iam::108362741642:role/agencyheight-production-ecs-task-role"},
      "Action": ["s3:PutObject", "s3:PutObjectAcl", "s3:GetObject", "s3:DeleteObject"],
      "Resource": "arn:aws:s3:::hobnob-dms/qr-codes/*"
    },
    {
      "Sid": "PublicReadQrCodes",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::hobnob-dms/qr-codes/*"
    }
  ]
}
EOF

aws s3api put-bucket-policy \
  --bucket hobnob-dms \
  --profile ri-prod-parakram \
  --policy file:///tmp/hobnob-dms-bucket-policy-rollback.json
```

## Follow-ups (not in this change)

- After the dest team's upload/download service refactor ships and is
  verified to send `ACL=bucket-owner-full-control` on every PutObject:
  add a `Condition` block on `s3:PutObject` requiring
  `s3:x-amz-acl == "bucket-owner-full-control"` to enforce ownership at
  the bucket-policy layer.
- Decide whether `s3:AbortMultipartUpload` and
  `s3:ListBucketMultipartUploads` should be added (depends on whether the
  refactored service does multipart uploads and needs cleanup ability).
- Revisit Public Access Block. All four flags currently `false`; the only
  truly-public statement is `PublicReadQrCodes`. Consider tightening to
  `BlockPublicAcls=true, IgnorePublicAcls=true` while leaving
  `BlockPublicPolicy=false, RestrictPublicBuckets=false` so the policy-based
  public read still works.
