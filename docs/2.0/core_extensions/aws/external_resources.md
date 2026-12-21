---
layout: docu
redirect_from:
- /docs/current/core_extensions/aws/external_resources
- /docs/preview/core_extensions/aws/external_resources
- /docs/stable/core_extensions/aws/external_resources
title: AWS External Resources
---

Beyond authentication, the `aws` extension manages AWS resources from SQL and attaches them as DuckDB databases. It does so through DuckDB's [external resources]({% link docs/2.0/resources/overview.md %}) feature, which gives every kind of resource one lifecycle (`CREATE EXTERNAL RESOURCE`, `SHOW ALL EXTERNAL RESOURCES`, `ATTACH TO EXTERNAL RESOURCE`, `DESTROY EXTERNAL RESOURCE`), and through plain table functions for the individual operations. All of them authenticate with the [AWS secrets]({% link docs/2.0/core_extensions/aws/secret_type.md %}) described in this section; every function accepts `secret := '⟨name⟩'` to pick one explicitly.

The extension registers the following [external resource types]({% link docs/2.0/resources/resource_types.md %}):

| Type | Kind | Resource |
|---|---|---|
| `aws.s3.bucket` | `storage` | A general-purpose S3 bucket |
| `aws.s3tables.bucket` | `catalog` | An S3 Tables table bucket, attached through the [`iceberg` extension]({% link docs/2.0/core_extensions/iceberg/overview.md %}) |
| `aws.cloudformation.stack` | `storage` | A CloudFormation stack, attachable when its template exposes a DuckDB connection |
| `aws.system-table` | `catalog` | The Iceberg tables AWS services publish as inventories and logs |

The complete function reference, generated from the descriptions the functions register, lives in the [duckdb-aws repository](https://github.com/duckdb/duckdb-aws#s3-buckets-and-s3-tables).

## S3 Buckets

The `s3_*` table functions list and manage general-purpose S3 buckets:

```sql
FROM s3_buckets(region := 'eu-central-1');
FROM s3_create_bucket('my-bucket', region := 'eu-central-1', versioning := true, tags := MAP {'team': 'data'});
FROM s3_get_bucket('my-bucket');
FROM s3_bucket_tags('my-bucket');
FROM s3_update_bucket('my-bucket', tags := MAP {'team': 'analytics'});
FROM s3_delete_bucket('my-bucket');
```

`s3_create_bucket` tags the bucket with `created-by = duckdb`, can enable versioning and block public access, and returns a handle the other `s3_*` functions accept in place of the name. `dry_run := true` resolves region and credentials without making an S3 call. The same buckets are the external resource type `aws.s3.bucket`.

## S3 Tables

The `s3tables_*` table functions manage [Amazon S3 Tables](https://docs.aws.amazon.com/AmazonS3/latest/userguide/s3-tables.html) table buckets, namespaces, and tables:

```sql
FROM s3tables_table_buckets('eu-central-1');          -- or a list of regions, or every default region without an argument
FROM s3tables_namespaces('arn:aws:s3tables:eu-central-1:123456789012:bucket/my-tables');
FROM s3tables_tables('arn:aws:s3tables:eu-central-1:123456789012:bucket/my-tables');
FROM s3tables_create_table_bucket('my-tables', region := 'eu-central-1');
FROM s3tables_delete_table_bucket('arn:aws:s3tables:eu-central-1:123456789012:bucket/my-tables');
```

A table bucket is the external resource type `aws.s3tables.bucket`; attaching it reads the tables through the [`iceberg` extension]({% link docs/2.0/core_extensions/iceberg/overview.md %}).

## Attaching AWS Resources by ARN

`ATTACH 'arn:aws:⟨service⟩:⟨region⟩:⟨account⟩:⟨resource⟩'`{:.language-sql .highlight} routes to the storage type that serves the ARN's service, with the ARN as its path. Region, account, and resource are read off the ARN and cannot be set as `ATTACH` options. An explicit `TYPE` names the storage type directly instead.

| ARN | Default type |
|---|---|
| `arn:aws:s3tables:⟨region⟩:⟨account⟩:bucket/⟨name⟩` | `iceberg` (core extension, autoloaded) |
| `arn:aws:rds:⟨region⟩:⟨account⟩:db:⟨instance-id⟩` | `rds`, the extension's RDS-over-Postgres attach |
| `arn:aws:redshift:⟨region⟩:⟨account⟩:namespace:⟨id⟩` | `redshift`; also `TYPE redshift_postgres` |
| `arn:aws:redshift-serverless:⟨region⟩:⟨account⟩:workgroup/⟨id⟩` or `namespace/⟨id⟩` | `redshift`; also `TYPE redshift_postgres` |
| `arn:aws:athena:⟨region⟩:⟨account⟩:⟨resource⟩` | `athena` |

```sql
ATTACH 'arn:aws:s3tables:us-east-1:123456789012:bucket/my-tables' AS tables;
SELECT * FROM tables.my_namespace.my_table;
```

`TYPE redshift` and `TYPE athena` are served by the [AWS service extensions]({% link docs/2.0/extensions/thirdparty_extensions/aws/overview.md %}) published at `aws.amazon.com`; each has to be installed from there first (`CREATE EXTENSION REPOSITORY aws.amazon.com; INSTALL redshift FROM aws.amazon.com;`{:.language-sql .highlight}, likewise for `athena`) and is loaded on first use. For a Redshift ARN without `TYPE`, the `aws` extension first resolves the cluster, workgroup, or namespace to its endpoint through the Redshift APIs, since the `redshift` extension makes no AWS calls of its own. `TYPE redshift_postgres` is the `aws` extension's own attach, which hands a connection string to the [`postgres` extension]({% link docs/2.0/core_extensions/postgres/overview.md %}); it also takes a bare identifier: `ATTACH '⟨cluster-id⟩' AS db (TYPE redshift_postgres, REGION '⟨region⟩')`{:.language-sql .highlight}.

## CloudFormation Stacks

Any CloudFormation stack is an external resource of type `aws.cloudformation.stack`:

```sql
CREATE EXTERNAL RESOURCE 'aws.cloudformation.stack' AS box
    (REGION 'eu-central-1', TEMPLATE 'https://example.com/template.yaml', MachineType 't4g.small');
SHOW ALL EXTERNAL RESOURCES WITH TYPE 'aws.cloudformation.stack';
DESTROY EXTERNAL RESOURCE box;
```

`TEMPLATE` (a URL or the template body) and `REGION` are required; every other parameter is passed to the template. `MAX_DURATION`, in whole hours, sets a `MaxDurationHours` template parameter when the template declares one and tags the stack with the deadline. The stack is tagged `duckdb-external-resource-type`, which is how discovery and `REGISTER EXTERNAL RESOURCE ... FROM '⟨stack name or id⟩'` tell the extension's stacks from others.

A stack is attachable when its template exposes the connection as outputs with a `DuckDB` prefix: `DuckDBUri` is the `ATTACH` path, `DuckDBAttachedDbType` its `TYPE`, and any other `DuckDB⟨Option⟩` an `ATTACH` option in snake case (`DuckDBToken` is `token`, `DuckDBReadOnly` is `read_only`).

## AWS System Tables

AWS services publish inventories and logs as Apache Iceberg tables in AWS-managed S3 table buckets named `aws-⟨service⟩`, one per service, account, and region: S3 Metadata (`aws-s3`), the Glue Data Catalog export (`aws-catalog`), Athena usage (`aws-athena`), Redshift (`aws-redshift`), and CloudWatch Logs (`aws-cloudwatch`). Once a family is enabled in the owning service, the extension finds and reads its tables through the S3 Tables API alone:

```sql
FROM aws_system_tables();                                                       -- every system table in the default regions
FROM aws_system_tables(region := 'us-east-1');                                  -- one region
FROM aws_system_table('aws-catalog', 'glue', 'tables', region := 'us-east-1');  -- scan one table through iceberg_scan
FROM aws_system_table_families();                                               -- the known families and what enables each
```

The same tables are the external resource type `aws.system-table`. A family is enabled with `CREATE EXTERNAL RESOURCE`, named by the resource type it is the inventory of, and `DESTROY` turns it off again (for S3 Metadata this deletes the bucket's journal and inventory tables, never the bucket's objects):

```sql
CREATE EXTERNAL RESOURCE 'aws.system-table' AS meta (TYPE 'aws.s3.bucket', BUCKET 'my-bucket', REGION 'us-east-1');
ATTACH TO EXTERNAL RESOURCE meta AS m;             -- the aws-s3 bucket, default schema b_my-bucket
SELECT count(*) FROM m.inventory;
DESTROY EXTERNAL RESOURCE meta;
```

The S3 Metadata configuration calls are also available directly as the `s3_bucket_metadata_configuration`, `s3_create_bucket_metadata_configuration`, and `s3_delete_bucket_metadata_configuration` functions.
