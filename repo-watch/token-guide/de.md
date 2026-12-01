# Ein Nur-Lese-Token erstellen

_Machine-translated from the [English guide](en.md)._

Für öffentliche Repos brauchst du kein Token. Ohne Token erlaubt GitHub nur 60 Anfragen pro Stunde und IP-Adresse; jedes Repo braucht bis zu 5 Anfragen pro Prüfung, daher prüft das Plugin dann seltener. Review-Anfragen brauchen immer ein Token. Mit Token sind es 5.000 pro Stunde, unveränderte Antworten zählen nicht, und für private Repos ist es Pflicht.

**Wisse, wo das Token liegt.** Repo Watch speichert es unverschlüsselt in den Stream-Deck-Einstellungen auf deinem Computer. Jedes Programm, das unter deinem Benutzerkonto läuft, kann es lesen, ebenso jeder, der eine Kopie dieser Einstellungen bekommt, etwa aus einem Backup oder einem synchronisierten Profilordner. Gib dem Token deshalb so wenig Rechte wie möglich: nur lesen, nur die Repos, die du verfolgst, und mit Ablaufdatum. Gelangt es in falsche Hände, kann es dann nur diese Repos lesen, und nur bis es abläuft.

Verwende ein **Fine-grained**-Token. Es lässt sich auf Lesezugriff beschränken, ein klassisches Token nicht. Die GitHub-Oberfläche ist auf Englisch, deshalb stehen die Bezeichnungen unten im englischen Original.

1. Öffne [Settings → Developer settings → Personal access tokens → Fine-grained tokens](https://github.com/settings/personal-access-tokens) und klicke auf **Generate new token**.
   Schneller: Die Schaltfläche **Nur-Lese-Token auf GitHub erstellen** in den Plugin-Einstellungen oder [dieser Link](https://github.com/settings/personal-access-tokens/new?name=Stream%20Deck%20Repo%20Watch&description=Read-only%20token%20for%20the%20Repo%20Watch%20Stream%20Deck%20plugin&expires_in=90&contents=read&issues=read&pull_requests=read&actions=read) öffnet das Formular mit Name, 90 Tagen Laufzeit und den vier Leseberechtigungen unten bereits ausgefüllt. Eigentümer und Repos wählst du selbst.
2. **Token name**: ein Name, den du wiedererkennst, z. B. `Stream Deck Repo Watch`.
3. **Expiration** (Ablauf): wähle ein Datum. 90 Tage sind ein sinnvoller Standard. Wähle nicht „No expiration“: Ein Token, das nie abläuft, bleibt für jeden nützlich, der es findet. Nach Ablauf zeigen die Tasten „Token abgelehnt (401)“, bis du ein neues erstellst und einfügst.
4. **Resource owner**: dein Konto oder die Organisation, der die privaten Repos gehören. Ein Token gilt für genau einen Eigentümer. Verlangt eine Organisation eine Freigabe, kann das Token bis dahin nur öffentliche Repos lesen.
5. **Repository access**:
   - **Nur öffentliche Repos**: wähle **Public repositories**. Es sind keine Berechtigungen nötig.
   - **Private Repos**: wähle **Only select repositories** und nur die Repos, die du verfolgst. Nicht **All repositories**, das gilt auch für jedes Repo, das der Eigentümer später anlegt. Setze dann unter **Permissions → Repository permissions** **Contents**, **Issues**, **Pull requests** und **Actions** auf **Read-only**. GitHub fügt **Metadata: Read-only** automatisch hinzu. Alles andere bleibt auf **No access**; wähle nie **Read and write**. (Issues, Pull requests und Actions brauchen die Meldungen für neue Issues, PRs und CI-Fehler. Wenn du diese ausschaltest, lass sie auf No access.)
6. Klicke auf **Generate token**, kopiere es, füge es im Plugin in das Feld **Token** ein und klicke auf **Speichern**.

Jedes Token kann öffentliche Repos lesen. Ein Token für deine privaten Repos deckt also auch die öffentlichen ab.

**Wenn deine Organisation Fine-grained-Tokens blockiert.** Manche Organisationen erlauben sie nicht oder genehmigen sie nie. Dann nimm ein [klassisches Token](https://github.com/settings/tokens), in dieser Reihenfolge:

1. **Die benötigten Repos sind öffentlich**: ein klassisches Token **ohne Scopes**. Es kann öffentliche Informationen lesen und sonst nichts.
2. **Letzter Ausweg für private Repos**: ein klassisches Token nur mit dem Scope `repo`. Sei dir im Klaren, was das bedeutet: `repo` gewährt Lese- **und Schreibzugriff** auf alle privaten Repos, auf die du zugreifen kannst, in jeder Organisation, und lässt sich nicht einschränken. Gib ihm die kürzeste Laufzeit, mit der du leben kannst, wähle keinen weiteren Scope und ersetze es durch ein Fine-grained-Token, sobald deine Organisation das erlaubt. Nutzt die Organisation SAML Single Sign-on, musst du das Token zusätzlich dafür freigeben (**Configure SSO** auf der Seite des Tokens).

Speicherst du ein klassisches Token mit einem Scope, der etwas ändern kann (`repo`, `public_repo`, `workflow`, `admin:…`, `write:…`, `delete_repo` usw.), zeigen die Einstellungen eine Warnung, solange es gespeichert ist. Repo Watch braucht keinen davon.

**Wenn ein Token in falsche Hände gerät** oder du das Plugin nicht mehr nutzt, lösche es in deinen [GitHub-Token-Einstellungen](https://github.com/settings/personal-access-tokens). Es aus dem Plugin zu entfernen, widerruft es nicht.

Quellen: [Managing your personal access tokens](https://docs.github.com/de/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens), [List releases](https://docs.github.com/de/rest/releases/releases#list-releases), [List commits](https://docs.github.com/de/rest/commits/commits#list-commits), [Scopes for OAuth apps](https://docs.github.com/de/apps/oauth-apps/building-oauth-apps/scopes-for-oauth-apps).
