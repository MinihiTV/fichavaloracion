# Ficha de valoración fisioterapéutica

Página web para registrar fichas fisioterapéuticas (datos personales, consulta, antecedentes y goniometría con rangos AO/AAOS) y buscarlas en un archivo compartido `fichas.json`.

## Archivos

- `index.html`: la ficha completa (no necesita instalar nada).
- `fichas.json`: el archivo compartido. Todas las personas que visiten la página verán y podrán buscar las fichas que estén aquí.

## Publicar en GitHub Pages

1. Cree un repositorio nuevo en GitHub (por ejemplo `ficha-fisioterapia`).
2. Suba `index.html` y `fichas.json` (botón **Add file → Upload files**).
3. Vaya a **Settings → Pages**, en *Branch* elija `main` y la carpeta `/ (root)`, y pulse **Save**.
4. En uno o dos minutos la página estará en `https://SU-USUARIO.github.io/ficha-fisioterapia/`.

## Agregar fichas al archivo compartido

1. Llene la ficha en la página (se guarda en su navegador).
2. Abra **Fichas guardadas** y pulse **fichas.json actualizado (para GitHub)**. El archivo descargado junta las fichas que ya estaban publicadas con las suyas, sin duplicar.
3. En el repositorio, abra **Add file → Upload files**, suba ese `fichas.json` (reemplaza al anterior) y pulse **Commit changes**.
4. En uno o dos minutos, cualquier visitante verá las fichas nuevas en la pestaña **Archivo compartido**.

Si varias personas agregan fichas, conviene que una sola (por ejemplo el docente o un responsable) reciba los archivos y suba el `fichas.json` final, para no reemplazar el trabajo de otra persona.

## Privacidad

El repositorio público y su `fichas.json` los puede leer cualquier persona en internet. No suba cédulas, teléfonos ni direcciones de pacientes reales; use casos de ejemplo o datos anonimizados. Si necesita privacidad, haga el repositorio privado (GitHub Pages privado requiere un plan de pago) o use la versión que está dentro de Claude.
