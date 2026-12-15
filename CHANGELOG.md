# Changelog

All notable changes to this project will be documented in this file.

## [1.1.0](https://github.com/ganexcloud/terraform-aws-cloud-custodian/compare/v1.0.1...v1.1.0) (2026-12-15)

### Features

* **iam:** make access key creation optional ([#5](https://github.com/ganexcloud/terraform-aws-cloud-custodian/issues/5)) ([233e07a](https://github.com/ganexcloud/terraform-aws-cloud-custodian/commit/233e07a11d0b70aea8e243243a537d68d4463003))

## [1.0.1](https://github.com/ganexcloud/terraform-aws-cloud-custodian/compare/v1.0.0...v1.0.1) (2026-11-03)

### Bug Fixes

* **iam:** restore optional ses policy compatibility ([#4](https://github.com/ganexcloud/terraform-aws-cloud-custodian/issues/4)) ([5741891](https://github.com/ganexcloud/terraform-aws-cloud-custodian/commit/57418911df2607c358e390ce51f1592b066a977a))

## [1.0.0](https://github.com/ganexcloud/terraform-aws-cloud-custodian/compare/v0.1.0...v1.0.0) (2026-08-07)

### ⚠ BREAKING CHANGES

* stabilize the public v1 module contract without removing variables or outputs.

* fix(ci): skip mock tests on Terraform 1.6

* fix(ci): use local provider mirror for Terraform 1.6

* fix(ci): align validation with terraform-aws-budget template

### Features

* modernize terraform-aws-cloud-custodian module ([#1](https://github.com/ganexcloud/terraform-aws-cloud-custodian/issues/1)) ([026981e](https://github.com/ganexcloud/terraform-aws-cloud-custodian/commit/026981e1134d04ba75d5afa4228a450d84fe627f))
