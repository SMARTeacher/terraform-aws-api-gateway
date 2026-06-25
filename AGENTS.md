# terraform-aws-api-gateway

A reusable Terraform module for provisioning an AWS API Gateway REST API.
It creates the REST API from an OpenAPI specification, plus a deployment,
stage, method settings, optional CloudWatch access logging, optional REST
API resource policy, and an optional VPC Link for private integrations.

## Usage

Invoke the module against the repo root (see `examples/complete/main.tf`):

```hcl
module "api_gateway" {
  source = "../../"

  openapi_config = { /* OpenAPI 3.0.1 spec */ }
  logging_level  = "INFO"
  context        = module.this.context
}
```

Key inputs (`variables.tf`):

- `openapi_config` (string) — the OpenAPI spec body for the API.
- `endpoint_type` (string, default `REGIONAL`) — one of `EDGE`,
  `REGIONAL`, `PRIVATE` (validated).
- `logging_level` (string, default `INFO`) — `OFF`, `INFO`, or `ERROR`
  (validated); `OFF` skips the CloudWatch log group.
- `metrics_enabled` / `xray_tracing_enabled` (bool, default `false`).
- `access_log_format` (string) — access log JSON format.
- `rest_api_policy` (string, default `null`) — IAM resource policy.
- `private_link_target_arns` (list(string), default `[]`) — non-empty
  enables an `aws_api_gateway_vpc_link`.
- `stage_name`, `log_group_name`, `permissions_boundary`,
  `iam_tags_enabled`.

Resources created (`main.tf`): `aws_api_gateway_rest_api`,
`aws_api_gateway_deployment`, `aws_api_gateway_stage`,
`aws_api_gateway_method_settings`, optional `aws_api_gateway_rest_api_policy`,
optional `aws_api_gateway_vpc_link`, and the `cloudposse/cloudwatch-logs/aws`
log group module.

Outputs (`outputs.tf`): `id`, `root_resource_id`, `created_date`,
`execution_arn`, `arn`, `invoke_url`, `stage_arn`.

Requires Terraform `>= 0.13` and AWS provider `>= 3.0` (`versions.tf`).
