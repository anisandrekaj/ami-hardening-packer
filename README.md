# ami-hardening-packer

> **CIS-hardened AMI builds with Packer — base Linux, NVIDIA CUDA variant, Docker pre-installed.**
> Automated security scanning · Audit logs baked in · Production-ready for EKS node groups.

[![Packer](https://img.shields.io/badge/Packer-≥1.9-02A8EF?style=flat-square&logo=packer)](https://packer.io)
[![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazon-aws&logoColor=white)](https://aws.amazon.com)
[![CIS](https://img.shields.io/badge/CIS-Level_1-red?style=flat-square)](https://cisecurity.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)

---

## Overview

Packer templates for building hardened, production-ready AMIs for use as EKS node group base images. All AMIs are built from Amazon Linux 2 and apply CIS Level 1 hardening, CloudWatch agent, and SSM agent. The GPU variant additionally installs NVIDIA drivers, CUDA toolkit, and the Docker NVIDIA container runtime.

---

## AMI Variants

| AMI | Use Case | Key Additions |
|---|---|---|
| `base-hardened` | General-purpose EKS nodes | CIS L1, CloudWatch, SSM, Docker |
| `gpu-cuda` | ML inference / training nodes | All of base + NVIDIA drivers, CUDA 12.x, nvidia-container-toolkit |

---

## Repository Structure

```
ami-hardening-packer/
├── base-hardened.pkr.hcl           # Base CIS-hardened AMI
├── gpu-cuda.pkr.hcl                # GPU AMI (inherits base)
├── variables.pkrvars.hcl.example   # Template — copy to variables.pkrvars.hcl
├── scripts/
│   ├── 01-update-packages.sh       # Full OS package update
│   ├── 02-cis-hardening.sh         # CIS Level 1 controls
│   ├── 03-install-docker.sh        # Docker CE + daemon config
│   ├── 04-install-cloudwatch.sh    # CloudWatch agent
│   ├── 05-install-ssm.sh           # AWS SSM agent
│   ├── 06-install-nvidia.sh        # NVIDIA GPU drivers (GPU AMI only)
│   ├── 07-install-cuda.sh          # CUDA toolkit (GPU AMI only)
│   ├── 08-install-nvidia-runtime.sh # nvidia-container-toolkit (GPU AMI only)
│   └── 09-audit-log-config.sh      # auditd rules
├── tests/
│   ├── cis-controls.sh             # Verify key CIS controls post-build
│   └── gpu-smoke-test.sh           # Verify NVIDIA driver + CUDA installation
└── README.md
```

---

## Prerequisites

- Packer ≥ 1.9
- AWS CLI configured with permissions to create EC2 instances, AMIs, and security groups
- An existing VPC and subnet (or use the default VPC for builds)

---

## Build

### 1. Configure Variables

```bash
cp variables.pkrvars.hcl.example variables.pkrvars.hcl
```

```hcl
# variables.pkrvars.hcl
aws_region      = "eu-west-1"
vpc_id          = "vpc-0abc123"
subnet_id       = "subnet-0def456"
instance_type   = "t3.medium"        # For base AMI
gpu_instance    = "g4dn.xlarge"      # For GPU AMI
ami_name_prefix = "hardened"
```

### 2. Build Base AMI

```bash
packer init base-hardened.pkr.hcl
packer validate -var-file=variables.pkrvars.hcl base-hardened.pkr.hcl
packer build -var-file=variables.pkrvars.hcl base-hardened.pkr.hcl
```

### 3. Build GPU AMI

```bash
packer init gpu-cuda.pkr.hcl
packer validate -var-file=variables.pkrvars.hcl gpu-cuda.pkr.hcl
packer build -var-file=variables.pkrvars.hcl gpu-cuda.pkr.hcl
```

Build time: ~12 min (base), ~25 min (GPU).

---

## CIS Level 1 Controls Applied

Key hardening applied by `scripts/02-cis-hardening.sh`:

| Control | Description |
|---|---|
| 1.1.x | Filesystem partition hardening (noexec, nosuid on /tmp, /var/tmp) |
| 1.4.x | Bootloader password protection |
| 2.x | Service minimisation — only required services enabled |
| 3.x | Network hardening (IP forwarding disabled, ICMP redirect rejection) |
| 4.x | auditd rules for privileged commands, file access, auth events |
| 5.x | SSH hardening (Protocol 2, no root login, MaxAuthTries 4, idle timeout) |
| 6.x | User accounts: password policy, no empty passwords, inactive account lock |

Run post-build verification:
```bash
bash tests/cis-controls.sh <instance-ip>
```

---

## GPU Smoke Test

After building the GPU AMI, launch a test instance and verify:

```bash
bash tests/gpu-smoke-test.sh <instance-ip>

# Expected output:
# ✓ nvidia-smi: NVIDIA-SMI 545.x — driver installed
# ✓ CUDA: nvcc 12.x — toolkit installed
# ✓ Docker: nvidia-container-toolkit present
# ✓ GPU accessible from container: device /dev/nvidia0 found
```

---

## Using in Terraform (EKS Node Group)

```hcl
data "aws_ami" "gpu_hardened" {
  most_recent = true
  owners      = ["self"]

  filter {
    name   = "name"
    values = ["hardened-gpu-cuda-*"]
  }
}

resource "aws_eks_node_group" "gpu" {
  # ...
  launch_template {
    id      = aws_launch_template.gpu.id
    version = "$Latest"
  }
}

resource "aws_launch_template" "gpu" {
  image_id      = data.aws_ami.gpu_hardened.id
  instance_type = "g4dn.xlarge"
  # ...
}
```

---

## License

MIT — see [LICENSE](LICENSE)
