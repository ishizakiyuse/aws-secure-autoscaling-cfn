# AWS セキュア・自己修復型 Web基盤構築（Session Manager / Auto Scaling / CloudWatch）

## 1. プロジェクト概要
実務の運用保守・設計現場で求められる「踏み台サーバー・SSH開放を廃止したセキュア運用」「障害時の自動復旧（自己修復）」「リソース監視と自動アラート通知」をテーマに、CloudFormation（YAML）を用いて一気通貫でコード化（IaC）しました。

---

## 2. システム構成図

```mermaid
flowchart LR
    User([インターネット / ユーザー]) -->|HTTP: 80| IGW[Internet Gateway]
    Admin([運用管理者]) -.->|HTTPS経由・ポート22不要| SSM[Systems Manager<br>Session Manager]

    subgraph VPC [VPC: 10.1.0.0/16]
        IGW --> ALB[ALB: alb-sg]

        subgraph ASG [Auto Scaling Group: 最小2台〜最大4台]
            subgraph AZ1 [ap-northeast-1a]
                EC2_1A[EC2: Webサーバー<br>IAM Role付与 / SSH閉鎖]
            end
            subgraph AZ2 [ap-northeast-1c]
                EC2_1C[EC2: Webサーバー<br>IAM Role付与 / SSH閉鎖]
            end
        end

        ALB -->|HTTP: 80| EC2_1A
        ALB -->|HTTP: 80| EC2_1C
        SSM -.->|IAM認証| EC2_1A
        SSM -.->|IAM認証| EC2_1C
    end

    ASG -->|CPU使用率メトリクス| CW[CloudWatch Alarm<br>閾値: 70%超過]
    CW -->|障害検知トリガー| SNS[Amazon SNS]
    SNS -->|メール自動通知| Email([管理者メール])
```

---

## 3. 使用技術・AWSサービス一覧

| カテゴリ | サービス / 技術 | 用途・設計意図 |
| :--- | :--- | :--- |
| **セキュリティ・運用接続** | IAM Role, Systems Manager (Session Manager), Security Group | SSH（22番ポート）開放および踏み台サーバーを完全廃止し、IAM権限のみで安全なサーバー操作を実現 |
| **高可用性・自己修復** | Auto Scaling, Launch Template, ALB | 片系サーバーの異常終了やダウン時に自動で新規インスタンスを起動・復旧（自己修復）する構成 |
| **可観測性・監視通知** | CloudWatch Alarm, Amazon SNS | CPU使用率の閾値超過を自動検知し、SNS経由で運用担当者へメールアラートを即時通知 |
| **ネットワーク・IaC** | VPC, Subnet (Multi-AZ), CloudFormation (YAML) | 独自CIDR (`10.1.0.0/16`) 設計および全リソースのコード化・自動構築/削除 |

---

## 4. 工夫したポイント（実務視点の設計意図）

1. **ゼロトラストを意識したSSHポート完全閉鎖（Session Manager導入）**
   * セキュリティグループからインバウンドの22番ポート（SSH）を完全に削除し、秘密鍵ファイルの管理リスクや総当たり攻撃（ブルートフォース）の経路を遮断しました。
   * EC2へ `AmazonSSMManagedInstanceCore` ポリシーを付与したIAMロールをアタッチし、AWSコンソールからSession Manager経由で安全にログイン・操作できる運用設計としています。
2. **Auto Scalingによる無停止・自己修復（Auto-Healing）の実装**
   * 起動テンプレート（Launch Template）にUserDataおよびメタデータ取得（IMDSv2対応）を組み込み、起動したEC2が自身のAZ（アベイラビリティーゾーン）とインスタンスIDを自動表示するよう実装しました。
   * 検証として稼働中のEC2を1台強制終了させた際、ELBヘルスチェック連携によりAuto Scalingが異常を検知し、数分以内に新しいインスタンスを自動起動して2台体制へ自己修復する挙動を確認しました。
3. **監視設計のコード化（CloudWatch ＋ SNS）**
   * 「作って終わり」ではなく運用フェーズを見据え、Auto Scalingグループ全体の平均CPU使用率が70%を超過した際にCloudWatchアラームが発火し、SNSトピック経由でメール通知される仕組みをテンプレート内に組み込みました。

---

## 5. 動作確認エビデンス
<img width="1737" height="735" alt="FireShot Capture 646 - i-041f880c5d341621c session - Session Manager - システムマネージャー - New Pr_ -  562984408789-qirshxud ap-northeast-1 console aws amazon com" src="https://github.com/user-attachments/assets/39784014-b66c-48c3-83bb-bfe9cdb6500c" />
<img width="1737" height="735" alt="FireShot Capture 647 -  -  secure-myalb-x7qqmofbm4oh-757795011 ap-northeast-1 elb amazonaws com" src="https://github.com/user-attachments/assets/c0697bce-c635-4b7e-8366-45712769253e" />
<img width="1737" height="735" alt="FireShot Capture 648 - インスタンス - EC2 - New Project_ -  562984408789-qirshxud ap-northeast-1 console aws amazon com" src="https://github.com/user-attachments/assets/62d0bff7-c503-4c33-acff-690575b3442a" />



---

## 6. 学習上の位置づけと本番適用に向けた改善点

本リポジトリは「Session ManagerによるSSH（22番ポート）閉鎖とAuto Scalingの自己修復挙動の検証」を目的とした**基礎検証編**として構築しました。実際の本番環境へ適用する際は、セキュリティと運用保守性をさらに高めるため、以下の設計改善が必要であると認識しております（発展編である [aws-terraform-closed-network-monitoring](https://github.com/ishizakiyuse/-aws-terraform-closed-network-monitoring)にて実装済みです）。

1. **ネットワークの完全プライベート化（外部公開面の最小化）**
   * **現状の課題**: 検証コスト（NAT Gateway費用）を抑えるため、EC2インスタンスをパブリックサブネットへ配置し、パブリックIPを付与しています。
   * **本番適用時の改善策**: EC2をプライベートサブネットへ配置してパブリックIPを完全に廃止し、外部公開はALBのみに限定します。AWSサービスとの通信はVPCエンドポイント経由で行い、外部からの攻撃面を遮断します。
2. **秘匿情報（シークレット）の暗号化・自動管理**
   * **現状の課題**: データベース等の認証情報を扱う場合、テンプレートやUserDataへの直書き・平文管理はセキュリティリスクとなります。
   * **本番適用時の改善策**: `AWS Secrets Manager` と `KMS` を組み合わせて認証情報を暗号化保管し、実行時にIAMロール経由で安全に取得・自動ローテーションする設計を採用します。
