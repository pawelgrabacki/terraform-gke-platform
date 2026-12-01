## terraform-gke-platform


Rough Project structure for now
```
terraform-gke-platform/
├── .github/
│   └── workflows/           # CI: fmt, validate, tflint, plan
│  
├── bootstrap/               # one-time: state bucket, CI service account
├── modules/
│   ├── network/             # VPC, subnets, NAT
│   ├── gke/                 # cluster, node pools
│   └── iam/                 # service accounts, roles
│       ├── main.tf
│       ├── variables.tf
│       ├── outputs.tf
│       ├── versions.tf
│       └── README.md
├── environments/
│   ├── dev/
│   │   ├── main.tf          # calls the modules
│   │   ├── backend.tf       # GCS state, prefix "dev"
│   │   ├── variables.tf
│   │   └── example.tfvars
│   └── prod/
├── docs/                    # architecture diagram, decisions
├── .gitignore
├── .pre-commit-config.yaml
├── .tflint.hcl
├── CHANGELOG.md
├── LICENSE
└── README.md

```
changelog here [CHANGELOG.md](./CHANGELOG.md)  
license [MIT License](./LICENSE).






