# 创建只读令牌

_Machine-translated from the [English guide](en.md)._

如果你跟踪的仓库都是公开仓库，就不需要令牌。没有令牌时，GitHub 对每个 IP 地址每小时只允许 60 次请求；每个仓库每次检查最多使用 5 次请求，因此插件会降低检查频率。评审请求提醒始终需要令牌。使用令牌后上限提高到每小时 5,000 次，未变化的响应不计数，私有仓库则必须使用令牌。

**请了解令牌保存在哪里。** Repo Watch 将令牌以未加密形式保存在你电脑上的 Stream Deck 设置中。任何以你的用户账号运行的程序都能读取它，拿到这些设置副本的人（例如来自备份或同步的用户配置文件夹）也能读取。所以请让令牌的权限尽可能小：只读、只限你跟踪的仓库、设置有效期。这样即使泄露，它也只能读取这些仓库，而且只到过期为止。

请使用**细粒度（fine-grained）**令牌。与经典令牌不同，它可以限制为只读。GitHub 界面为英文，因此下面的字段名保留英文原文。

1. 打开 [Settings → Developer settings → Personal access tokens → Fine-grained tokens](https://github.com/settings/personal-access-tokens)，点击 **Generate new token**。
   更快的方法：插件设置中的 **在 GitHub 上创建只读令牌** 按钮，或[这个链接](https://github.com/settings/personal-access-tokens/new?name=Stream%20Deck%20Repo%20Watch&description=Read-only%20token%20for%20the%20Repo%20Watch%20Stream%20Deck%20plugin&expires_in=90&contents=read&issues=read&pull_requests=read&actions=read)，会打开已预填名称、90 天有效期和下面四项只读权限的表单。所有者和仓库由你自己选择。
2. **Token name**：一个便于识别的名称，例如 `Stream Deck Repo Watch`。
3. **Expiration**（有效期）：选择一个日期。90 天是合理的默认值。不要选择“No expiration”：永不过期的令牌对拿到它的人一直有用。令牌过期后，按键会显示“令牌被拒绝 (401)”，直到你新建一个并粘贴进来。
4. **Resource owner**：你的账号，或拥有这些私有仓库的组织。一个令牌只能对应一个所有者。如果组织要求审批，在管理员批准之前，令牌只能读取公开仓库。
5. **Repository access**：
   - **仅公开仓库**：选择 **Public repositories**，不需要任何权限。
   - **私有仓库**：选择 **Only select repositories**，并且只选你跟踪的仓库。不要选 **All repositories**，它还会包含所有者以后新建的所有仓库。然后在 **Permissions → Repository permissions** 中将 **Contents**、**Issues**、**Pull requests** 和 **Actions** 设为 **Read-only**。GitHub 会自动添加 **Metadata: Read-only**。其余全部保持 **No access**，绝不要选择 **Read and write**。（Issues、Pull requests 和 Actions 用于新议题、新 PR 和 CI 失败提醒。如果关闭这些提醒，可保持 No access。）
6. 点击 **Generate token**，复制令牌，粘贴到插件的**令牌**输入框，然后点击**保存**。

任何令牌都能读取公开仓库，所以为私有仓库创建的令牌也能覆盖你跟踪的公开仓库。

**如果你的组织禁止细粒度令牌。** 有些组织不允许或从不批准细粒度令牌。这时请按以下优先顺序使用[经典令牌](https://github.com/settings/tokens)：

1. **需要的仓库都是公开的**：一个**不勾选任何 scope** 的经典令牌。它只能读取公开信息，别的都做不了。
2. **私有仓库的最后手段**：只带 `repo` scope 的经典令牌。请清楚这意味着什么：`repo` 授予你能访问的所有组织中所有私有仓库的读取**和写入**权限，而且无法缩小范围。请给它你能接受的最短有效期，不要勾选其他 scope，并在组织允许后立即换成细粒度令牌。如果组织使用 SAML 单点登录，还需要为该组织授权此令牌（令牌页面上的 **Configure SSO**）。

如果你保存的经典令牌带有任何能做出更改的 scope（`repo`、`public_repo`、`workflow`、`admin:…`、`write:…`、`delete_repo` 等），在它保存期间设置面板会显示警告。Repo Watch 完全不需要这些 scope。

**如果令牌泄露**，或你不再使用此插件，请在 [GitHub 令牌设置](https://github.com/settings/personal-access-tokens)中删除它。仅从插件中移除并不会吊销它。

来源：[Managing your personal access tokens](https://docs.github.com/zh/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens)、[List releases](https://docs.github.com/zh/rest/releases/releases#list-releases)、[List commits](https://docs.github.com/zh/rest/commits/commits#list-commits)、[Scopes for OAuth apps](https://docs.github.com/zh/apps/oauth-apps/building-oauth-apps/scopes-for-oauth-apps)。
