terraform-aws-cloud-custodian

## IAM access key

The module creates an IAM access key by default when `create_iam_user` is `true`.
Set `create_iam_access_key = false` in your module block to provision the user
and its permissions without creating a key. When `create_iam_user` is `false`,
the module never creates an access key.

If the module already manages a key, applying this change with
`create_iam_access_key = false` deletes that key. Switch any workloads that use
it to replacement credentials before applying. Re-enabling key creation after
deletion creates a new key.
