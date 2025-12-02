# TFDrift Testing & Validation - Implementation Plan

## Overview
This document outlines the testing and validation work performed on the TFDrift tool to verify its drift detection capabilities across AWS infrastructure.

## Objectives
1. Validate TFDrift functionality with real AWS resources
2. Test drift detection capabilities for S3 and SQS services
3. Generate HTML reports for drift visualization
4. Document the testing process and results

## Implementation Steps

### 1. Environment Setup
- **AWS Authentication**: Configure Okta-based AWS CLI access
  - Client ID: `0oav1kba2mcAalbPx1t7`
  - Org Domain: `telnyx.okta.com`
  - AWS Account: `144076755730`
  - Role: `infra-bare-metal-squad-okta`
  - Region: `us-west-2`

- **Build TFDrift**: Compile the Go binary
  ```bash
  go build -o tfdrift .
  ```

### 2. Test Infrastructure Deployment

#### S3 Bucket Test (examples/terraform-drift-s3)
- **Resource**: S3 bucket for drift detection testing
- **Modified Configuration**: Updated bucket name to ensure uniqueness
  - Changed from: `terraform-drift-demo-bucket`
  - Changed to: `terraform-drift-demo-bucket-raoh-telnyx`
- **Deployment Steps**:
  ```bash
  cd examples/terraform-drift-s3
  terraform init
  terraform plan
  terraform apply
  ```

#### SQS Queue Test (examples/terraform-drift-sqs)
- **Resource**: SQS queue for drift detection testing
- **Deployment Steps**:
  ```bash
  cd examples/terraform-drift-sqs
  terraform init
  terraform plan
  terraform apply
  ```

### 3. Drift Creation & Detection

#### Creating Drift
To validate drift detection, manual changes were made outside of Terraform:

**S3 Bucket Drift**:
- Added manual tag via AWS Console: `ManualChange = DriftTest`
- This tag is not defined in Terraform configuration

**SQS Queue Drift**:
- Changed `VisibilityTimeout` from 30 to 60 seconds via AWS CLI
- Terraform configuration expects 30 seconds

#### Running Drift Scans
```bash
# Scan individual project
./tfdrift scan --path examples/terraform-drift-s3

# Scan all examples with HTML report
./tfdrift scan --path examples/ --html

# Generate HTML report for single project
./tfdrift scan --path examples/terraform-drift-s3 --html
```

### 4. Validation Results

**Expected Behavior**:
- ✅ TFDrift detects configuration drift when resources are modified outside Terraform
- ✅ Console output shows drift status in tabular format
- ✅ HTML report generation works correctly
- ✅ Scan completes within reasonable time (~45-60 seconds per project)

**Actual Results**:
- ✅ Drift successfully detected for both S3 and SQS resources
- ✅ HTML reports generated at `index.html`
- ✅ Console output displays project name, version, and drift status

## Changes Made

### Modified Files
1. **examples/terraform-drift-s3/variables.tf**
   - Updated default bucket name to avoid naming conflicts
   - Reason: S3 bucket names must be globally unique

### Generated Files (Not for Commit)
- `tfdrift` - Compiled binary
- `index.html` - Drift detection HTML report
- `.terraform.lock.hcl` files - Terraform provider lock files
- `*.tfplan` files - Terraform plan outputs

## Testing Checklist

- [x] Build TFDrift binary successfully
- [x] Deploy S3 bucket via Terraform
- [x] Deploy SQS queue via Terraform
- [x] Create manual drift on S3 bucket
- [x] Create manual drift on SQS queue
- [x] Run drift scan on individual project
- [x] Run drift scan on all examples
- [x] Generate HTML report
- [x] Verify drift detection accuracy
- [x] Confirm scan performance is acceptable

## Recommendations

### For Production Use
1. **Unique Resource Naming**: Implement dynamic naming with timestamps or random suffixes
2. **Cleanup Process**: Add destroy steps in documentation for test resources
3. **CI/CD Integration**: Consider automated drift detection in pipeline (as mentioned in README)
4. **Notification System**: Add alerting when drift is detected

### Documentation Improvements
1. Add troubleshooting section for common AWS authentication issues
2. Include examples of different drift scenarios
3. Document expected scan times for various project sizes

## Cleanup Instructions

To destroy the test infrastructure:
```bash
# S3 bucket
cd examples/terraform-drift-s3
terraform destroy

# SQS queue
cd examples/terraform-drift-sqs
terraform destroy
```

## Timeline
- Environment Setup: ~15 minutes
- Infrastructure Deployment: ~5 minutes
- Drift Creation & Testing: ~10 minutes
- Validation & Documentation: ~20 minutes
- **Total Time**: ~50 minutes

## Conclusion
TFDrift successfully detects infrastructure drift for AWS resources. The tool works as expected according to the README documentation. The testing validated core functionality including:
- Terraform project discovery
- Drift detection accuracy
- HTML report generation
- Console output formatting

The tool is ready for further integration testing and production evaluation.
