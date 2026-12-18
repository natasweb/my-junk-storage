# AWS IAM と IAM Identity Center の整理と CLI ログインの制限方針

## 1. IAM と IAM Identity Center（IAM ID）の違い

| 観点 | IAM | IAM Identity Center |
|---|---|---|
| 範囲 | 1つの AWS アカウント | Organizations 全体（複数アカウント） |
| 主な対象 | ワークロード（EC2、Lambda など）、アカウント間の連携 | 人（社員・開発者） |
| 認証情報 | IAM ユーザーは長期キー、ロールは一時認証情報 | 常に一時認証情報 |
| 外部 IdP 連携 | アカウントごとに SAML/OIDC プロバイダーを設定 | 1か所で設定すれば全アカウントに適用 |
| 権限の実体 | ポリシー、ロール | 許可セット（実体は各アカウントに作られる IAM ロール `AWSReservedSSO_...`） |

- Identity Center は IAM の上に作られています。最終的に何ができるかは IAM ポリシーで決まります。
- 推奨される使い方は、人のアクセスには Identity Center、アプリやサービスには IAM ロール、ルートユーザーは MFA を設定して普段は使わない、という形です。

## 2. CLI でのログイン方法

| 種類 | コマンド | 補足 |
|---|---|---|
| IAM ユーザー | `aws login` | 2025 年 11 月に追加（AWS CLI v2.32.0 以降）。コンソールのサインインを使って一時認証情報を取得し、最大 12 時間まで自動で更新する。ブラウザがない環境では `--remote` を使う |
| IAM ユーザー（従来の方法） | `aws configure` | アクセスキー（長期の認証情報）を使う |
| IAM Identity Center | `aws configure sso`（最初の1回）→ `aws sso login` | 1回のログインで、同じ SSO セッションを共有するプロファイルをすべて使える |

## 3. `aws login` の権限について

- `aws login` で得た認証情報には、サインインした IAM ユーザーと同じ権限が付きます。
- CLI のときだけ権限を狭める設定はありません。`signin` の条件キーで制御できるのは、`aws login` を使えるかどうかとセッションの長さまでです。

## 4. 方針

- **IAM ユーザー**：コンソール専用にして、CLI からは使えないようにする。
- **IAM Identity Center**：CLI 用に使い、許可セットで権限を狭める。

## 5. IAM ユーザーで CLI を使えなくする手順

### 5.1 CLI 用の認証情報を得る経路と塞ぎ方

| 経路 | 塞ぎ方 |
|---|---|
| `aws login` | `signin:AuthorizeOAuth2Access` と `signin:CreateOAuth2Token` を Deny する |
| アクセスキー | 既存のキーを削除し、`iam:CreateAccessKey` と `iam:UpdateAccessKey` を Deny する |
| CloudShell | `cloudshell:*` を Deny する（CloudShell も塞ぎたい場合） |

### 5.2 既存のアクセスキーを削除する

```
aws iam list-access-keys --user-name <IAMユーザー名>
aws iam delete-access-key --user-name <IAMユーザー名> --access-key-id <キーID>
```

削除したキーは元に戻せません。不安な場合は、先に `aws iam update-access-key --status Inactive` で無効化し、影響がないことを確かめてから削除します。

### 5.3 IAM ユーザーに Deny ポリシーを付ける

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyAwsLogin",
      "Effect": "Deny",
      "Action": [
        "signin:AuthorizeOAuth2Access",
        "signin:CreateOAuth2Token"
      ],
      "Resource": [
        "arn:aws:signin:*:*:oauth2/public-client/localhost",
        "arn:aws:signin:*:*:oauth2/public-client/remote"
      ]
    },
    {
      "Sid": "DenyAccessKeys",
      "Effect": "Deny",
      "Action": [
        "iam:CreateAccessKey",
        "iam:UpdateAccessKey"
      ],
      "Resource": "arn:aws:iam::*:user/${aws:username}"
    },
    {
      "Sid": "DenyCloudShell",
      "Effect": "Deny",
      "Action": "cloudshell:*",
      "Resource": "*"
    }
  ]
}
```

- `aws login` 用の Deny では、Resource を OAuth クライアントの ARN だけにしています。`console` リソースまで Deny すると、コンソールへのサインインに影響する可能性があるためです。
- 管理者権限を持つユーザーには、許可を外すだけでは足りません。明示的な Deny が必要です。

## 6. IAM Identity Center を CLI で使う

- CLI 用に権限を狭めた許可セットを作り、IAM Identity Center のユーザーに割り当てます。
- `aws configure sso` でプロファイルを作り、`aws sso login` でログインします。

## 7. 確認する点

| # | 確認内容 | 方法 |
|---|---|---|
| 1 | ルートユーザーではなく IAM ユーザーを使っていること | `aws sts get-caller-identity` の `Arn` が `:user/...` になっていること（`:root` ではないこと） |
| 2 | 既存のアクセスキーを使っているスクリプトやツールがないこと | 削除前に、キーの最終使用日時（`aws iam get-access-key-last-used`）と利用先を確認する |
| 3 | `aws login` が使えなくなったこと | `aws login` で IAM ユーザーのセッションを選んだときに失敗すること |
| 4 | コンソールへのサインインと普段の操作に影響がないこと | ポリシーを付けたあとにコンソールで確認する |
| 5 | コンソール用 IAM ユーザーに MFA が設定されていること | IAM コンソールの「セキュリティ認証情報」で確認する |
| 6 | IAM Identity Center の許可セットが必要十分な権限になっていること | `aws sso login` 後に、必要な操作ができ、不要な操作が拒否されることを確認する |

## 8. 注意点

- **Deny ポリシーは自分で外せる**：IAM ユーザーが管理者権限を持っていれば、このポリシーを自分で外せます。ミスや認証情報の流出に備える効果はありますが、本人を完全に縛るものではありません。外せないようにするには Organizations の SCP を使います。ただし SCP はメンバーアカウントにしか効かず、管理アカウントには効きません。
- **IAM Identity Center の「CLI 専用」は運用で守る**：アクセスポータルからは同じ許可セットでコンソールにも入れるため、CLI 専用にする設定はありません。許可セットの権限を狭めておけば、コンソールから入っても同じ範囲の操作しかできません。
- **`aws login` は新しい機能**：Deny を付けたときの実際の挙動はまだ情報が少ないです。確認点 3 と 4 は必ず実際に試してください。

## 9. 参考

- [aws login コマンドリファレンス](https://docs.aws.amazon.com/cli/latest/reference/login/)
- [Login for AWS local development using console credentials](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-sign-in.html)
- [AWS Sign-In のアクション・リソース・条件キー](https://docs.aws.amazon.com/service-authorization/latest/reference/list_awssignin.html)
