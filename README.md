# Yáax Tree — Atlas botánico escolar

Sitio estático responsive preparado para publicarse en GitHub Pages o Netlify.

## Contenido
- `index.html`: página completa, estilos y lógica de navegación.
- `assets/trees/`: 12 fotografías de los ejemplares extraídas de los PDF de las fichas.
- Catálogo con búsqueda y 12 fichas individuales.
- Rutas individuales mediante parámetro `?arbol=YT-001` ... `?arbol=YT-012`.
- Centro de códigos QR que genera un QR general y 12 QR individuales, descargables en PNG.

## Probar en computadora
Abre `index.html` en un navegador moderno con conexión a internet. La generación de QR carga QRCode.js desde CDN.

## Publicar en GitHub Pages
1. Crea una cuenta en https://github.com/ si aún no tienes.
2. Crea un repositorio público, por ejemplo `yaax-tree`.
3. Sube **todo el contenido de esta carpeta** (index.html, README.md y assets).
4. En el repositorio entra a Settings → Pages.
5. En Build and deployment selecciona `Deploy from a branch`, branch `main`, folder `/ (root)` y guarda.
6. Espera a que GitHub muestre la URL pública del sitio.
7. Abre la URL en un celular y prueba las 12 fichas.
8. Entra al apartado “Códigos QR” del sitio publicado. Descarga el QR general y los individuales desde ahí.

## Importante sobre los QR
No descargues ni imprimas los QR desde una copia local (`file://`). Deben generarse después de publicar el sitio, para que incluyan el dominio público definitivo. Si el sitio se mueve a otro dominio o ruta, los QR anteriores deberán regenerarse.

## Editar información
Los registros de los árboles están en el arreglo `trees` dentro de `index.html`. Cada objeto incluye `id`, `name`, `scientific`, `image` y `sections`. Para cambiar una ficha, edita el texto correspondiente y conserva su ID. Las fotografías se guardan en `assets/trees/`.

## Nota de fidelidad
Los textos se incorporaron a partir de las fichas PDF entregadas. Se conservaron las repeticiones y los fragmentos incompletos que aparecen en los documentos; no se completaron con datos inventados. Los usos medicinales se presentan como contenido documental, no como indicaciones de tratamiento.
