# Créer un jeton en lecture seule

_Machine-translated from the [English guide](en.md)._

Si tous vos dépôts sont publics, aucun jeton n'est nécessaire. Sans jeton, GitHub n'autorise que 60 requêtes par heure et par adresse IP ; chaque dépôt utilise jusqu'à 5 requêtes par vérification, le plugin vérifiera donc moins souvent. Les revues demandées exigent toujours un jeton. Avec un jeton, la limite passe à 5 000 par heure, les réponses inchangées ne comptent pas, et il est obligatoire pour les dépôts privés.

**Sachez où le jeton est conservé.** Repo Watch le stocke sans chiffrement dans les réglages de Stream Deck sur votre ordinateur. Tout programme exécuté sous votre compte utilisateur peut le lire, tout comme quiconque obtient une copie de ces réglages, par exemple depuis une sauvegarde ou un dossier de profil synchronisé. Donnez-lui donc le moins de pouvoir possible : lecture seule, limité aux dépôts que vous suivez, et avec une date d'expiration. S'il fuite, il ne pourra alors lire que ces dépôts, et seulement jusqu'à son expiration.

Utilisez un jeton **fine-grained** : contrairement à un jeton classique, il peut être limité à la lecture seule. L'interface de GitHub est en anglais, les libellés sont donc indiqués en anglais.

1. Ouvrez [Settings → Developer settings → Personal access tokens → Fine-grained tokens](https://github.com/settings/personal-access-tokens) et cliquez sur **Generate new token**.
   Plus rapide : le bouton **Créer un jeton en lecture seule sur GitHub** dans les réglages du plugin, ou [ce lien](https://github.com/settings/personal-access-tokens/new?name=Stream%20Deck%20Repo%20Watch&description=Read-only%20token%20for%20the%20Repo%20Watch%20Stream%20Deck%20plugin&expires_in=90&contents=read&issues=read&pull_requests=read&actions=read), ouvre le formulaire avec le nom, une expiration à 90 jours et les quatre autorisations en lecture seule ci-dessous déjà remplis. Vous choisissez vous-même le propriétaire et les dépôts.
2. **Token name** : un nom reconnaissable, par exemple `Stream Deck Repo Watch`.
3. **Expiration** : choisissez une date. 90 jours est un bon choix par défaut. Ne choisissez pas « No expiration » : un jeton qui n'expire jamais reste utilisable par quiconque le trouve. À l'expiration, les touches affichent « Jeton refusé (401) » jusqu'à ce que vous en créiez un nouveau et le colliez.
4. **Resource owner** : votre compte, ou l'organisation propriétaire des dépôts privés. Un jeton ne couvre qu'un seul propriétaire. Si l'organisation exige une approbation, le jeton ne pourra lire que les dépôts publics tant qu'un administrateur ne l'a pas approuvé.
5. **Repository access** :
   - **Dépôts publics uniquement** : choisissez **Public repositories**. Aucune autorisation n'est nécessaire.
   - **Dépôts privés** : choisissez **Only select repositories** et uniquement les dépôts que vous suivez. Pas **All repositories**, qui couvre aussi tout dépôt que le propriétaire créera plus tard. Puis, sous **Permissions → Repository permissions**, réglez **Contents**, **Issues**, **Pull requests** et **Actions** sur **Read-only**. GitHub ajoute **Metadata: Read-only** automatiquement. Laissez tout le reste sur **No access** et ne choisissez jamais **Read and write**. (Issues, Pull requests et Actions servent aux alertes de nouvelles issues, nouvelles PR et CI en échec. Laissez-les sur No access si vous désactivez ces alertes.)
6. Cliquez sur **Generate token**, copiez-le, collez-le dans le champ **Jeton** du plugin et cliquez sur **Enregistrer**.

Tout jeton peut lire les dépôts publics : un jeton créé pour vos dépôts privés couvre donc aussi les dépôts publics suivis.

**Si votre organisation bloque les jetons fine-grained.** Certaines organisations ne les autorisent pas ou ne les approuvent jamais. Utilisez alors un [jeton classique](https://github.com/settings/tokens), dans cet ordre de préférence :

1. **Les dépôts dont vous avez besoin sont publics** : un jeton classique **sans aucun scope** coché. Il peut lire les informations publiques, rien d'autre.
2. **En dernier recours, pour des dépôts privés** : un jeton classique avec uniquement le scope `repo`. Mesurez ce que cela implique : `repo` donne un accès en lecture **et en écriture** à tous les dépôts privés auxquels vous avez accès, dans toutes les organisations, et ne peut pas être restreint. Donnez-lui l'expiration la plus courte possible, ne cochez aucun autre scope et remplacez-le par un jeton fine-grained dès que votre organisation le permet. Si l'organisation utilise l'authentification unique SAML, autorisez aussi le jeton pour elle (**Configure SSO** sur la page du jeton).

Si vous enregistrez un jeton classique avec un scope qui permet de modifier quelque chose (`repo`, `public_repo`, `workflow`, `admin:…`, `write:…`, `delete_repo`, etc.), les réglages affichent un avertissement tant qu'il est enregistré. Repo Watch n'en a jamais besoin.

**Si un jeton fuite**, ou si vous n'utilisez plus le plugin, supprimez-le dans vos [réglages de jetons GitHub](https://github.com/settings/personal-access-tokens). Le retirer du plugin ne le révoque pas.

Sources : [Managing your personal access tokens](https://docs.github.com/fr/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens), [List releases](https://docs.github.com/fr/rest/releases/releases#list-releases), [List commits](https://docs.github.com/fr/rest/commits/commits#list-commits), [Scopes for OAuth apps](https://docs.github.com/fr/apps/oauth-apps/building-oauth-apps/scopes-for-oauth-apps).
