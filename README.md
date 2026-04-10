# trivy-terraform-demo

Trivy を使って Terraform コードのミスコンフィギュレーションを静的解析で検知するデモリポジトリ。

`insecure/` に意図的に脆弱な設定を含む Terraform コードを配置し、`secure/` に修正済みのコードを配置している。Trivy のスキャンで検知される項目と、修正内容を比較できる。

## Trivy とは

[Trivy](https://github.com/aquasecurity/trivy) は Aqua Security 社が開発する OSS の脆弱性スキャナー。コンテナイメージ、ファイルシステム、Git リポジトリに加え、Terraform や CloudFormation などの IaC コードのミスコンフィギュレーション検知にも対応している。

## ディレクトリ構成

```
trivy-terraform-demo/
├── .github/workflows/trivy.yml   # GitHub Actions CI
├── insecure/                      # 脆弱な Terraform コード
│   ├── provider.tf
│   ├── s3.tf
│   ├── sg.tf
│   ├── rds.tf
│   ├── iam.tf
│   └── cloudtrail.tf
├── secure/                        # 修正済み Terraform コード
│   ├── provider.tf
│   ├── s3.tf
│   ├── sg.tf
│   ├── rds.tf
│   ├── iam.tf
│   └── cloudtrail.tf
├── LICENSE
└── README.md
```

## ローカルでの実行方法

```bash
# インストール（Homebrew）
brew install trivy

# insecure/ をスキャン
trivy config insecure/

# secure/ をスキャン（FAILURES: 0 になることを確認）
trivy config secure/

# severity でフィルタリング
trivy config --severity HIGH,CRITICAL insecure/

# PASSED も含めて全結果を表示
trivy config --include-non-failures insecure/
```

## 検知結果サマリ（insecure/）

Trivy v0.69.3 でスキャンした結果、**27 件の FAILURES** を検知。

### S3 (`insecure/s3.tf`) — 11 FAILURES

| AVD ID | Severity | 内容 | 修正内容 |
| :-- | :-- | :-- | :-- |
| [AWS-0086](https://avd.aquasec.com/misconfig/aws-0086) | HIGH | パブリック ACL をブロックしていない | `aws_s3_bucket_public_access_block` で `block_public_acls = true` |
| [AWS-0087](https://avd.aquasec.com/misconfig/aws-0087) | HIGH | パブリックポリシーをブロックしていない | `block_public_policy = true` |
| [AWS-0089](https://avd.aquasec.com/misconfig/aws-0089) | LOW | アクセスログが無効 | `aws_s3_bucket_logging` でログバケットを設定 |
| [AWS-0090](https://avd.aquasec.com/misconfig/aws-0090) | MEDIUM | バージョニングが無効 | `aws_s3_bucket_versioning` で `status = "Enabled"` |
| [AWS-0091](https://avd.aquasec.com/misconfig/aws-0091) | HIGH | パブリック ACL を無視していない | `ignore_public_acls = true` |
| [AWS-0092](https://avd.aquasec.com/misconfig/aws-0092) | HIGH | パブリック ACL (`public-read`) が設定されている | ACL リソースを削除し、パブリックアクセスブロックを設定 |
| [AWS-0093](https://avd.aquasec.com/misconfig/aws-0093) | HIGH | パブリックバケットを制限していない | `restrict_public_buckets = true` |
| [AWS-0094](https://avd.aquasec.com/misconfig/aws-0094) | LOW | パブリックアクセスブロックが未設定 | `aws_s3_bucket_public_access_block` を追加 |
| [AWS-0132](https://avd.aquasec.com/misconfig/aws-0132) | HIGH | CMK による暗号化が未設定 | KMS キーを作成し `kms_master_key_id` を指定 |
| [AWS-0161](https://avd.aquasec.com/misconfig/aws-0161) | CRITICAL | CloudTrail 用 S3 バケットが公開されている | パブリックアクセスブロックで保護 |
| [AWS-0163](https://avd.aquasec.com/misconfig/aws-0163) | LOW | CloudTrail 用 S3 バケットのログが無効 | ログバケットへのアクセスログを有効化 |

### Security Group (`insecure/sg.tf`) — 6 FAILURES

| AVD ID | Severity | 内容 | 修正内容 |
| :-- | :-- | :-- | :-- |
| [AWS-0104](https://avd.aquasec.com/misconfig/aws-0104) | CRITICAL | 全 IP への無制限なアウトバウンドを許可 | egress を内部ネットワーク CIDR に制限 |
| [AWS-0107](https://avd.aquasec.com/misconfig/aws-0107) | HIGH | 全 IP からの無制限なインバウンドを許可（x2） | HTTPS のみ許可、SSH は特定 CIDR に制限 |
| [AWS-0124](https://avd.aquasec.com/misconfig/aws-0124) | LOW | ルールに description がない（x3） | 各ルールに `description` を追加 |

### RDS (`insecure/rds.tf`) — 6 FAILURES

| AVD ID | Severity | 内容 | 修正内容 |
| :-- | :-- | :-- | :-- |
| [AWS-0077](https://avd.aquasec.com/misconfig/aws-0077) | MEDIUM | バックアップ保持期間が短い | `backup_retention_period = 7` |
| [AWS-0080](https://avd.aquasec.com/misconfig/aws-0080) | HIGH | ストレージ暗号化が無効 | `storage_encrypted = true` |
| [AWS-0133](https://avd.aquasec.com/misconfig/aws-0133) | LOW | Performance Insights が無効 | `performance_insights_enabled = true` + CMK 暗号化 |
| [AWS-0176](https://avd.aquasec.com/misconfig/aws-0176) | MEDIUM | IAM 認証が無効 | `iam_database_authentication_enabled = true` |
| [AWS-0177](https://avd.aquasec.com/misconfig/aws-0177) | MEDIUM | 削除保護が無効 | `deletion_protection = true` |
| [AWS-0180](https://avd.aquasec.com/misconfig/aws-0180) | HIGH | パブリックアクセスが有効 | `publicly_accessible = false` |

### CloudTrail (`insecure/cloudtrail.tf`) — 4 FAILURES

| AVD ID | Severity | 内容 | 修正内容 |
| :-- | :-- | :-- | :-- |
| [AWS-0014](https://avd.aquasec.com/misconfig/aws-0014) | MEDIUM | 全リージョンが有効化されていない | `is_multi_region_trail = true` |
| [AWS-0015](https://avd.aquasec.com/misconfig/aws-0015) | HIGH | CMK による暗号化がない | KMS キーを作成し `kms_key_id` を指定 |
| [AWS-0016](https://avd.aquasec.com/misconfig/aws-0016) | HIGH | ログファイルバリデーションが無効 | `enable_log_file_validation = true` |
| [AWS-0162](https://avd.aquasec.com/misconfig/aws-0162) | LOW | CloudWatch Logs が未設定 | CloudWatch Logs グループとロールを設定 |

### IAM (`insecure/iam.tf`) — 0 FAILURES

Trivy v0.69.3 では、IAM ポリシーのワイルドカード（`Action: "*"`, `Resource: "*"`）に対する検知は行われなかった。Checkov では `CKV_AWS_1` / `CKV_AWS_289` / `CKV_AWS_290` として検知される項目。

## Checkov との比較

| 項目 | Checkov | Trivy |
| :-- | :-- | :-- |
| 開発元 | Prisma Cloud (Palo Alto Networks) | Aqua Security |
| チェック ID 体系 | `CKV_AWS_XXX`, `CKV2_AWS_XXX` | `AVD-AWS-XXXX` |
| severity 分類 | PASSED / FAILED のみ | CRITICAL / HIGH / MEDIUM / LOW |
| インストール | `pip install checkov` | `brew install trivy` |
| スキャンコマンド | `checkov -d <dir>` | `trivy config <dir>` |
| 対応範囲 | IaC 特化 | コンテナイメージ、ファイルシステム、IaC、SBOM など幅広い |
| カスタムポリシー | Python | Rego (OPA) |
| GitHub Actions | `bridgecrewio/checkov-action` | `aquasecurity/trivy-action` |
| PASSED 表示 | デフォルトで表示 | `--include-non-failures` フラグが必要 |

同じ Terraform コードに対する検知結果は [checkov-terraform-demo](https://github.com/codenote-net/checkov-terraform-demo) で確認できる。

## GitHub Actions

`main` ブランチへの push / pull request 時に自動スキャンが実行される。

- **scan-insecure**: `insecure/` をスキャン（FAILURES があっても CI は通す）
- **scan-secure**: `secure/` をスキャン（FAILURES があれば CI を落とす）

## 参考リンク

- [Trivy - GitHub](https://github.com/aquasecurity/trivy)
- [Trivy Documentation](https://aquasecurity.github.io/trivy/)
- [Aqua Vulnerability Database - Misconfigurations](https://avd.aquasec.com/misconfig/)
- [checkov-terraform-demo](https://github.com/codenote-net/checkov-terraform-demo) — Checkov 版との比較
