
# 🌐 AWS S3 Static Website (Terraform) — Quick Start

Minimal steps to deploy a static website to **AWS S3** with **Terraform**.

---

## ✅ Requirements
- Terraform **1.5+**
- AWS CLI **v2**
- An AWS account & an IAM user/role with S3 permissions

---

## ⚙️ 1) Get the code
```bash
git clone https://github.com/<your-org>/aws-tfm-website.git
cd aws-tfm-website
```

---

## 🔑 2) Configure AWS credentials (choose ONE)
**A. Named profile (recommended):**
```bash
aws configure --profile tfm-website
# enter AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY, default region (e.g., us-east-1)
```
Update `provider.tf` if needed:
```hcl
provider "aws" {
  region  = var.region
  profile = "tfm-website"
}
```

**B. Environment variables:**
```bash
export AWS_ACCESS_KEY_ID=AKIA...
export AWS_SECRET_ACCESS_KEY=...
export AWS_REGION=us-east-1
```

---

## 🧰 3) Set variables (bucket & region)
Create `terraform.tfvars` (edit values):
```hcl
bucketname = "my-unique-bucket-name-123"
region     = "us-east-1"
```

---

## 🚀 4) Deploy
```bash
terraform init
terraform fmt
terraform validate
terraform plan -out=tfplan
terraform apply tfplan
```
After apply, copy the **website URL** from Terraform outputs.

> (Optional) Upload additional site files later:
```bash
aws s3 sync ./public s3://my-unique-bucket-name-123 --delete
```

---

## 🗑️ 5) Destroy (when done)
```bash
terraform destroy
```

---

## 🔒 Quick Security Notes
- Never commit: `.terraform/`, `*.tfstate*`, or credentials.
- Prefer **AWS profiles** or short‑lived credentials (MFA).
- Keep S3 buckets **private**; use CloudFront for public delivery.
- Store Terraform state remotely (S3 + DynamoDB) for teams.

Add to `.gitignore`:
```gitignore
.terraform/
*.tfstate
*.tfstate.*
.terraform.lock.hcl
```

---

## 🧩 Useful
```bash
terraform output            # Show outputs after apply
terraform init -upgrade     # Refresh providers
```

Happy building! 🚀
