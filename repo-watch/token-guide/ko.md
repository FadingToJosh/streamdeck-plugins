# 읽기 전용 토큰 만들기

_Machine-translated from the [English guide](en.md)._

추적하는 저장소가 모두 공개 저장소라면 토큰이 필요 없습니다. 토큰이 없으면 GitHub는 IP 주소당 시간당 60회 요청만 허용하고, 저장소 하나가 확인할 때마다 최대 5회 요청을 쓰므로 확인 빈도가 줄어듭니다. 리뷰 요청 알림에는 항상 토큰이 필요합니다. 토큰을 쓰면 한도가 시간당 5,000회로 늘어나고, 변경 없는 응답은 계산되지 않으며, 비공개 저장소에는 토큰이 필수입니다.

**토큰이 어디에 저장되는지 알아 두세요.** Repo Watch는 토큰을 이 컴퓨터의 Stream Deck 설정에 암호화하지 않고 저장합니다. 내 사용자 계정으로 실행되는 모든 프로그램이 읽을 수 있고, 백업이나 동기화된 프로필 폴더 등에서 설정 사본을 얻은 사람도 읽을 수 있습니다. 그러니 토큰 권한은 최소로 주세요. 읽기 전용, 추적하는 저장소만, 만료일 지정. 그러면 유출되더라도 그 저장소만 읽을 수 있고, 그것도 만료될 때까지입니다.

**Fine-grained** 토큰을 사용하세요. 클래식 토큰과 달리 읽기 전용으로 제한할 수 있습니다. GitHub 화면이 영어이므로 항목 이름은 영어 그대로 적었습니다.

1. [Settings → Developer settings → Personal access tokens → Fine-grained tokens](https://github.com/settings/personal-access-tokens)를 열고 **Generate new token**을 클릭합니다.
   더 빠른 방법: 플러그인 설정의 **GitHub에서 읽기 전용 토큰 만들기** 버튼이나 [이 링크](https://github.com/settings/personal-access-tokens/new?name=Stream%20Deck%20Repo%20Watch&description=Read-only%20token%20for%20the%20Repo%20Watch%20Stream%20Deck%20plugin&expires_in=90&contents=read&issues=read&pull_requests=read&actions=read)를 쓰면 이름, 90일 만료, 아래 네 가지 읽기 전용 권한이 미리 채워진 양식이 열립니다. 소유자와 저장소는 직접 고릅니다.
2. **Token name**: 알아보기 쉬운 이름. 예: `Stream Deck Repo Watch`.
3. **Expiration**(만료): 날짜를 고릅니다. 90일이 무난합니다. 'No expiration'은 고르지 마세요. 만료되지 않는 토큰은 그것을 손에 넣은 사람에게 계속 쓸모가 있습니다. 만료되면 새 토큰을 만들어 붙여 넣을 때까지 키에 '토큰 거부됨 (401)'이 표시됩니다.
4. **Resource owner**: 내 계정 또는 비공개 저장소를 소유한 조직. 토큰 하나는 소유자 하나에만 적용됩니다. 조직에서 승인을 요구하면 관리자가 승인할 때까지 토큰은 공개 저장소만 읽을 수 있습니다.
5. **Repository access**:
   - **공개 저장소만**: **Public repositories**를 선택합니다. 권한은 필요 없습니다.
   - **비공개 저장소**: **Only select repositories**를 선택하고 추적하는 저장소만 고릅니다. **All repositories**는 소유자가 나중에 만드는 저장소까지 포함하므로 피하세요. 그다음 **Permissions → Repository permissions**에서 **Contents**, **Issues**, **Pull requests**, **Actions**를 **Read-only**로 설정합니다. **Metadata: Read-only**는 GitHub가 자동으로 추가합니다. 나머지는 모두 **No access**로 두고, **Read and write**는 절대 고르지 마세요. (Issues, Pull requests, Actions는 새 이슈, 새 PR, CI 실패 알림에 쓰입니다. 이 알림을 끄면 No access로 두어도 됩니다.)
6. **Generate token**을 클릭하고 토큰을 복사해 플러그인의 **토큰** 칸에 붙여 넣은 뒤 **저장**을 클릭합니다.

모든 토큰은 공개 저장소를 읽을 수 있으므로, 비공개 저장소용 토큰 하나로 추적 중인 공개 저장소도 함께 처리됩니다.

**조직이 fine-grained 토큰을 막는 경우.** 일부 조직은 이를 허용하지 않거나 승인하지 않습니다. 그럴 때는 [클래식 토큰](https://github.com/settings/tokens)을 다음 우선순위로 사용하세요.

1. **필요한 저장소가 공개 저장소인 경우**: 스코프를 **하나도 선택하지 않은** 클래식 토큰. 공개 정보만 읽을 수 있고 그 밖에는 아무것도 할 수 없습니다.
2. **비공개 저장소를 위한 최후의 수단**: `repo` 스코프만 있는 클래식 토큰. 그 의미를 분명히 알아 두세요. `repo`는 모든 조직에서 내가 접근할 수 있는 모든 비공개 저장소에 대한 읽기 **및 쓰기** 권한을 주며, 범위를 좁힐 수 없습니다. 감당할 수 있는 가장 짧은 만료 기간을 주고, 다른 스코프는 선택하지 말고, 조직이 허용하는 대로 fine-grained 토큰으로 바꾸세요. 조직이 SAML 싱글 사인온을 쓴다면 토큰을 해당 조직에 대해 승인해야 합니다(토큰 페이지의 **Configure SSO**).

무언가를 변경할 수 있는 스코프(`repo`, `public_repo`, `workflow`, `admin:…`, `write:…`, `delete_repo` 등)가 있는 클래식 토큰을 저장하면, 저장되어 있는 동안 설정 화면에 경고가 표시됩니다. Repo Watch에는 이 중 어느 것도 필요하지 않습니다.

**토큰이 유출되었거나** 플러그인을 더 이상 쓰지 않는다면 [GitHub 토큰 설정](https://github.com/settings/personal-access-tokens)에서 삭제하세요. 플러그인에서 지우는 것만으로는 폐기되지 않습니다.

출처: [Managing your personal access tokens](https://docs.github.com/ko/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens), [List releases](https://docs.github.com/ko/rest/releases/releases#list-releases), [List commits](https://docs.github.com/ko/rest/commits/commits#list-commits), [Scopes for OAuth apps](https://docs.github.com/ko/apps/oauth-apps/building-oauth-apps/scopes-for-oauth-apps).
