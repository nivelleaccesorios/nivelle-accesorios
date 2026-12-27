# NIVELLE Accesorios — tienda en GitHub Pages

Página sencilla y gratuita de la tienda: catálogo de 14 piezas con fotos reales,
buscador, filtros, carrito y pedido por WhatsApp (+1 849-448-2160).
Sin servidor, sin base de datos y sin tarjeta. Todo se hace desde la web de
GitHub, sin comandos.

## Publicarla paso a paso (una sola vez, ~10 minutos)

### 1. Crear la cuenta de GitHub
1. Entra a https://github.com y pulsa **Sign up**.
2. Escribe tu correo, crea una contraseña y elige tu **usuario**
   (ejemplo: `frawlins`). Ese usuario formará parte del enlace de la tienda,
   así que elige uno corto y fácil de dictar.
3. Confirma el correo con el código que te llegue.

### 2. Crear el repositorio
1. Ya dentro de GitHub, pulsa el **+** arriba a la derecha → **New repository**.
2. **Repository name:** escribe exactamente `nivelle-accesorios`
3. Marca **Public** (público; GitHub Pages gratis lo requiere).
4. No marques ninguna casilla de README ni .gitignore.
5. Pulsa **Create repository**.

### 3. Subir los archivos
1. En la página del repositorio vacío, pulsa el enlace
   **uploading an existing file**.
2. Descomprime el ZIP `nivelle-github-pages.zip` en tu computadora.
3. Arrastra **todo el contenido** de la carpeta (index.html, la carpeta
   assets, manifest.webmanifest, robots.txt, sitemap.xml y .nojekyll)
   a la zona de subida. Ojo: arrastra los archivos, no la carpeta que los
   contiene; `index.html` debe quedar en la raíz del repositorio.
4. Espera a que carguen todos y pulsa **Commit changes**.

### 4. Activar GitHub Pages
1. En el repositorio, entra a **Settings** (arriba) → **Pages** (menú izquierdo).
2. En **Build and deployment → Source** elige **Deploy from a branch**.
3. En **Branch** elige `main` y carpeta `/ (root)`. Pulsa **Save**.
4. Espera 1–2 minutos y recarga: arriba aparecerá tu enlace, algo como
   `https://TUUSUARIO.github.io/nivelle-accesorios/`
5. Ábrelo en tu celular y prueba: buscar una pieza, agregarla al carrito y
   tocar «Pedir por WhatsApp».

### 5. (Opcional, 2 minutos) Enlace bonito al compartir
Para que al compartir el enlace en WhatsApp/Instagram salga la foto y el
título correctos, edita en GitHub estos archivos cambiando `TUUSUARIO` por tu
usuario real: `index.html` (canonical y og:url/og:image), `sitemap.xml` y
`robots.txt`. En GitHub: abre el archivo → lápiz (Edit) → buscar y reemplazar
→ **Commit changes**. La tienda funciona igual sin este paso; solo mejora la
vista previa al compartir.

## Cómo actualizar precios y fotos después

Todo el catálogo vive en `index.html`, en la lista `PRODUCTS` (busca el
comentario «CATÁLOGO: edita aquí»).

- **Poner o cambiar un precio:** en la pieza, cambia `price:null` por
  `price:450` (el número en pesos, sin comas ni RD$). Para volver a
  «Precio a consultar», pon `price:null`.
- **Cambiar una foto:** sube la foto nueva a la carpeta `assets/products/`
  (en GitHub: entra a la carpeta → **Add file → Upload files**) y en la pieza
  cambia el nombre en `img:"assets/products/NOMBRE.webp"`. Acepta .webp,
  .jpg o .png; ideal foto vertical de unos 720 px de ancho.
- **Agregar una pieza:** copia una línea completa de la lista, pégala debajo,
  cambia `id` (único, sin espacios), `name`, `cat`, `mat`, `price`, `desc`,
  `img` e `ig` (enlace de su publicación de Instagram).
- **Quitar una pieza:** borra su línea completa de la lista.
- **Cambiar el WhatsApp:** edita `const WHATSAPP = "18494482160";` al inicio
  del catálogo (código de país + número, solo dígitos).

Cada cambio se guarda con **Commit changes** y la página se actualiza sola en
1–2 minutos.

## Qué NO hace esta versión

Es la tienda sencilla: no hay panel administrativo, ni registro de pedidos,
ni control de inventario ni finanzas. Los pedidos llegan por WhatsApp y la
disponibilidad, entrega y pago se confirman por ahí. La plataforma completa
queda guardada como respaldo para cuando se quiera dar ese paso.
