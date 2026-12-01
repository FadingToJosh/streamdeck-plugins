# 読み取り専用トークンの作成

_Machine-translated from the [English guide](en.md)._

追跡するリポジトリがすべて公開リポジトリなら、トークンは不要です。トークンなしの場合、GitHub の上限は IP アドレスごとに 1 時間 60 リクエストのみで、1 リポジトリにつき確認 1 回あたり最大 5 リクエストを使うため、確認の頻度は下がります。レビュー依頼には常にトークンが必要です。トークンを使うと上限は 1 時間 5,000 になり、変更のない応答はカウントされず、非公開リポジトリには必須です。

**トークンの保存場所を知っておいてください。** Repo Watch はトークンを、このコンピューターの Stream Deck 設定に暗号化せずに保存します。あなたのユーザーアカウントで動くプログラムはどれでも読み取れますし、バックアップや同期されたプロファイルフォルダーなどから設定のコピーを手に入れた人も読み取れます。そのため、トークンの権限はできるだけ小さくしてください。読み取り専用、追跡するリポジトリだけ、有効期限付き。こうしておけば、漏れてもそのリポジトリを読めるだけで、それも期限までです。

**Fine-grained** トークンを使ってください。クラシックトークンと違い、読み取り専用に制限できます。GitHub の画面は英語のため、項目名は英語のまま記載しています。

1. [Settings → Developer settings → Personal access tokens → Fine-grained tokens](https://github.com/settings/personal-access-tokens) を開き、**Generate new token** をクリックします。
   もっと早い方法：プラグイン設定の **GitHub で読み取り専用トークンを作成** ボタン、または[このリンク](https://github.com/settings/personal-access-tokens/new?name=Stream%20Deck%20Repo%20Watch&description=Read-only%20token%20for%20the%20Repo%20Watch%20Stream%20Deck%20plugin&expires_in=90&contents=read&issues=read&pull_requests=read&actions=read)を使うと、名前、90 日の有効期限、下記の 4 つの読み取り専用権限が入力済みのフォームが開きます。所有者とリポジトリは自分で選びます。
2. **Token name**：分かりやすい名前。例：`Stream Deck Repo Watch`。
3. **Expiration**（有効期限）：日付を選びます。90 日が無難です。「No expiration」は選ばないでください。期限のないトークンは、見つけた人にとってずっと使えるままです。期限が切れると、新しいトークンを作って貼り付けるまでキーに「トークン拒否 (401)」と表示されます。
4. **Resource owner**：自分のアカウント、または非公開リポジトリを所有する組織。1 つのトークンが対象にできる所有者は 1 つだけです。組織が承認を必須にしている場合、管理者が承認するまでトークンは公開リポジトリしか読めません。
5. **Repository access**：
   - **公開リポジトリのみ**：**Public repositories** を選びます。権限の設定は不要です。
   - **非公開リポジトリ**：**Only select repositories** を選び、追跡するリポジトリだけを選びます。**All repositories** は、所有者が後から作るリポジトリまで対象になるので避けてください。次に **Permissions → Repository permissions** で **Contents**、**Issues**、**Pull requests**、**Actions** を **Read-only** にします。**Metadata: Read-only** は GitHub が自動で追加します。それ以外はすべて **No access** のままにし、**Read and write** は決して選ばないでください。（Issues、Pull requests、Actions は新しい Issue、新しい PR、CI 失敗の通知に使います。これらの通知をオフにするなら No access のままで構いません。）
6. **Generate token** をクリックし、表示されたトークンをコピーして、プラグインの**トークン**欄に貼り付け、**保存**をクリックします。

どのトークンも公開リポジトリは読めるので、非公開リポジトリ用のトークンで追跡中の公開リポジトリもカバーされます。

**組織が fine-grained トークンを禁止している場合。** fine-grained トークンを許可しない、または承認しない組織もあります。その場合は[クラシックトークン](https://github.com/settings/tokens)を、次の優先順で使ってください。

1. **必要なリポジトリが公開リポジトリの場合**：スコープを**何も選ばない**クラシックトークン。公開情報を読めるだけで、それ以外は何もできません。
2. **最後の手段（非公開リポジトリ）**：`repo` スコープだけのクラシックトークン。意味を理解してください。`repo` は、あなたがアクセスできるすべての組織のすべての非公開リポジトリへの読み取り**と書き込み**を許可し、範囲を狭めることはできません。有効期限は許容できる範囲で最短にし、他のスコープは選ばず、組織が許可したらすぐに fine-grained トークンに置き換えてください。組織が SAML シングルサインオンを使っている場合は、トークンをその組織向けに承認する必要もあります（トークンのページの **Configure SSO**）。

変更ができるスコープ（`repo`、`public_repo`、`workflow`、`admin:…`、`write:…`、`delete_repo` など）を持つクラシックトークンを保存すると、保存している間は設定画面に警告が表示されます。Repo Watch はこれらを一切必要としません。

**トークンが漏れた場合**やプラグインを使わなくなった場合は、[GitHub のトークン設定](https://github.com/settings/personal-access-tokens)で削除してください。プラグインから外すだけでは無効になりません。

出典：[Managing your personal access tokens](https://docs.github.com/ja/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens)、[List releases](https://docs.github.com/ja/rest/releases/releases#list-releases)、[List commits](https://docs.github.com/ja/rest/commits/commits#list-commits)、[Scopes for OAuth apps](https://docs.github.com/ja/apps/oauth-apps/building-oauth-apps/scopes-for-oauth-apps)。
