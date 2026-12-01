# Crear un token de solo lectura

_Machine-translated from the [English guide](en.md)._

Si todos tus repos son públicos, no necesitas token. Sin token, GitHub solo permite 60 solicitudes por hora por dirección IP; cada repo usa hasta 5 por comprobación, así que el plugin comprobará con menos frecuencia. Las revisiones pedidas siempre necesitan token. Con token el límite sube a 5.000 por hora, las respuestas sin cambios no cuentan, y es obligatorio para repos privados.

**Ten claro dónde se guarda el token.** Repo Watch lo guarda sin cifrar en la configuración de Stream Deck de tu equipo. Cualquier programa que se ejecute con tu cuenta de usuario puede leerlo, y también cualquiera que obtenga una copia de esa configuración, por ejemplo de una copia de seguridad o de una carpeta de perfil sincronizada. Por eso, dale el menor poder posible: solo lectura, solo los repos que sigues y con fecha de caducidad. Si se filtra, solo podrá leer esos repos, y solo hasta que caduque.

Usa un token **fine-grained**: se puede limitar a solo lectura, a diferencia de un token clásico. La interfaz de GitHub está en inglés, así que los nombres de los campos aparecen en inglés.

1. Abre [Settings → Developer settings → Personal access tokens → Fine-grained tokens](https://github.com/settings/personal-access-tokens) y haz clic en **Generate new token**.
   Más rápido: el botón **Crear un token de solo lectura en GitHub** de la configuración del plugin, o [este enlace](https://github.com/settings/personal-access-tokens/new?name=Stream%20Deck%20Repo%20Watch&description=Read-only%20token%20for%20the%20Repo%20Watch%20Stream%20Deck%20plugin&expires_in=90&contents=read&issues=read&pull_requests=read&actions=read), abre el formulario con el nombre, una caducidad de 90 días y los cuatro permisos de solo lectura de abajo ya rellenados. Tú eliges el propietario y los repos.
2. **Token name**: un nombre que reconozcas, por ejemplo `Stream Deck Repo Watch`.
3. **Expiration** (caducidad): elige una fecha. 90 días es un valor razonable. No elijas «No expiration»: un token que nunca caduca sigue siendo útil para quien lo encuentre. Cuando caduque, las teclas mostrarán «Token rechazado (401)» hasta que crees uno nuevo y lo pegues.
4. **Resource owner**: tu cuenta o la organización propietaria de los repos privados. Un token sirve para un solo propietario. Si la organización exige aprobación, el token solo podrá leer repos públicos hasta que un administrador lo apruebe.
5. **Repository access**:
   - **Solo repos públicos**: elige **Public repositories**. No hace falta ningún permiso.
   - **Repos privados**: elige **Only select repositories** y solo los repos que sigues. No elijas **All repositories**, que incluye también cualquier repo que el propietario cree más adelante. Luego, en **Permissions → Repository permissions**, pon **Contents**, **Issues**, **Pull requests** y **Actions** en **Read-only**. GitHub añade **Metadata: Read-only** automáticamente. Deja todo lo demás en **No access** y nunca elijas **Read and write**. (Issues, Pull requests y Actions son para los avisos de issues nuevos, PRs nuevos y CI fallida. Déjalos en No access si desactivas esos avisos.)
6. Haz clic en **Generate token**, cópialo, pégalo en el campo **Token** del plugin y pulsa **Guardar**.

Todos los tokens pueden leer repos públicos, así que un token para tus repos privados también cubre los públicos.

**Si tu organización bloquea los tokens fine-grained.** Algunas organizaciones no los permiten o nunca los aprueban. En ese caso usa un [token clásico](https://github.com/settings/tokens), en este orden de preferencia:

1. **Los repos que necesitas son públicos**: un token clásico **sin ningún scope** marcado. Puede leer información pública y nada más.
2. **Último recurso, para repos privados**: un token clásico solo con el scope `repo`. Ten claro lo que implica: `repo` da acceso de lectura **y escritura** a todos los repos privados a los que tienes acceso, en todas las organizaciones, y no se puede limitar. Dale la caducidad más corta que puedas tolerar, no marques ningún otro scope y sustitúyelo por un token fine-grained en cuanto tu organización lo permita. Si la organización usa inicio de sesión único SAML, autoriza también el token para ella (**Configure SSO** en la página del token).

Si guardas un token clásico con algún scope que permita hacer cambios (`repo`, `public_repo`, `workflow`, `admin:…`, `write:…`, `delete_repo`, etc.), la configuración muestra un aviso mientras siga guardado. Repo Watch no necesita ninguno de ellos.

**Si un token se filtra**, o dejas de usar el plugin, bórralo en tu [configuración de tokens de GitHub](https://github.com/settings/personal-access-tokens). Quitarlo del plugin no lo revoca.

Fuentes: [Managing your personal access tokens](https://docs.github.com/es/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens), [List releases](https://docs.github.com/es/rest/releases/releases#list-releases), [List commits](https://docs.github.com/es/rest/commits/commits#list-commits), [Scopes for OAuth apps](https://docs.github.com/es/apps/oauth-apps/building-oauth-apps/scopes-for-oauth-apps).
