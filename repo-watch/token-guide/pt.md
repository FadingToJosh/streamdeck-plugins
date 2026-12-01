# Criar um token somente leitura

_Machine-translated from the [English guide](en.md)._

Se todos os repos forem públicos, você não precisa de token. Sem token, o GitHub permite só 60 requisições por hora por endereço IP; cada repo usa até 5 por verificação, então o plugin verificará com menos frequência. Revisões pedidas sempre precisam de token. Com token o limite sobe para 5.000 por hora, respostas sem mudança não contam, e ele é obrigatório para repos privados.

**Saiba onde o token fica guardado.** O Repo Watch o salva sem criptografia nas configurações do Stream Deck no seu computador. Qualquer programa rodando na sua conta de usuário pode lê-lo, assim como qualquer pessoa que obtenha uma cópia dessas configurações, por exemplo de um backup ou de uma pasta de perfil sincronizada. Por isso, dê ao token o mínimo de poder possível: somente leitura, só os repos que você acompanha e com data de validade. Se vazar, ele só poderá ler esses repos, e só até expirar.

Use um token **fine-grained**: ao contrário de um token clássico, ele pode ser limitado a somente leitura. A interface do GitHub está em inglês, por isso os nomes dos campos aparecem em inglês.

1. Abra [Settings → Developer settings → Personal access tokens → Fine-grained tokens](https://github.com/settings/personal-access-tokens) e clique em **Generate new token**.
   Mais rápido: o botão **Criar um token somente leitura no GitHub** nas configurações do plugin, ou [este link](https://github.com/settings/personal-access-tokens/new?name=Stream%20Deck%20Repo%20Watch&description=Read-only%20token%20for%20the%20Repo%20Watch%20Stream%20Deck%20plugin&expires_in=90&contents=read&issues=read&pull_requests=read&actions=read), abre o formulário com o nome, validade de 90 dias e as quatro permissões somente leitura abaixo já preenchidos. Você escolhe o dono e os repos.
2. **Token name**: um nome fácil de reconhecer, por exemplo `Stream Deck Repo Watch`.
3. **Expiration** (validade): escolha uma data. 90 dias é um bom padrão. Não escolha "No expiration": um token que nunca expira continua útil para quem o encontrar. Quando expirar, as teclas mostrarão "Token rejeitado (401)" até você criar um novo e colá-lo.
4. **Resource owner**: sua conta ou a organização dona dos repos privados. Um token vale para um único dono. Se a organização exigir aprovação, o token só conseguirá ler repos públicos até um administrador aprová-lo.
5. **Repository access**:
   - **Só repos públicos**: escolha **Public repositories**. Nenhuma permissão é necessária.
   - **Repos privados**: escolha **Only select repositories** e só os repos que você acompanha. Não escolha **All repositories**, que cobre também qualquer repo que o dono criar depois. Depois, em **Permissions → Repository permissions**, defina **Contents**, **Issues**, **Pull requests** e **Actions** como **Read-only**. O GitHub adiciona **Metadata: Read-only** automaticamente. Deixe todo o resto em **No access** e nunca escolha **Read and write**. (Issues, Pull requests e Actions servem para os alertas de novas issues, novos PRs e CI com falha. Deixe-os em No access se desativar esses alertas.)
6. Clique em **Generate token**, copie o token, cole no campo **Token** do plugin e clique em **Salvar**.

Qualquer token consegue ler repos públicos, então um token para seus repos privados também cobre os públicos que você monitora.

**Se sua organização bloqueia tokens fine-grained.** Algumas organizações não os permitem ou nunca os aprovam. Nesse caso, use um [token clássico](https://github.com/settings/tokens), nesta ordem de preferência:

1. **Os repos de que você precisa são públicos**: um token clássico **sem nenhum scope** marcado. Ele lê informações públicas e nada mais.
2. **Último recurso, para repos privados**: um token clássico só com o scope `repo`. Entenda o que isso significa: `repo` dá acesso de leitura **e escrita** a todos os repos privados a que você tem acesso, em todas as organizações, e não pode ser restringido. Dê a ele a validade mais curta que puder tolerar, não marque nenhum outro scope e troque-o por um token fine-grained assim que sua organização permitir. Se a organização usa login único SAML, autorize também o token para ela (**Configure SSO** na página do token).

Se você salvar um token clássico com algum scope que permita alterar algo (`repo`, `public_repo`, `workflow`, `admin:…`, `write:…`, `delete_repo` etc.), as configurações mostram um aviso enquanto ele estiver salvo. O Repo Watch nunca precisa de nenhum deles.

**Se um token vazar**, ou se você parar de usar o plugin, exclua-o nas [configurações de tokens do GitHub](https://github.com/settings/personal-access-tokens). Removê-lo do plugin não o revoga.

Fontes: [Managing your personal access tokens](https://docs.github.com/pt/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens), [List releases](https://docs.github.com/pt/rest/releases/releases#list-releases), [List commits](https://docs.github.com/pt/rest/commits/commits#list-commits), [Scopes for OAuth apps](https://docs.github.com/pt/apps/oauth-apps/building-oauth-apps/scopes-for-oauth-apps).
