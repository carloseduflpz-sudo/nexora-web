# Sitio web de Nexora Tech Consulting

Carpeta lista para subir a GitHub y publicar con Cloudflare Pages. Es un sitio estático: no necesita instalar nada ni "compilar".

## Qué hay en la carpeta

- `index.html` — la página principal (versión azul, con los colores del logo).

- `favicon.ico` e `img/` — logo, ícono de pestaña, ícono para celulares e imagen que aparece al compartir el enlace en WhatsApp o redes.

## 1. Subir la carpeta a GitHub (una sola vez)

1. Entra a https://github.com/new
2. Nombre del repositorio: `nexora-sitio-web`. Puede ser **Private**. Clic en **Create repository**.
3. En la página del repositorio vacío, clic en **uploading an existing file**.
4. Arrastra **todo el contenido** de esta carpeta (los archivos y la carpeta `img`, no la carpeta de afuera).
5. Clic en **Commit changes**.

## 2. Conectar el repositorio a Cloudflare Pages (una sola vez)

1. En Cloudflare: **Workers & Pages** → **Create** → pestaña **Pages** → **Connect to Git**.
2. Autoriza GitHub y elige el repositorio `nexora-sitio-web`.
3. Configuración de compilación:
   - Framework preset: **None**
   - Build command: *(dejar vacío)*
   - Build output directory: `/`
4. **Save and Deploy**. En un minuto tendrás una dirección tipo `nexora-sitio-web.pages.dev` para revisar.

## 3. Comprar y conectar el dominio

1. Si el dominio ya está registrado a nombre de ustedes, sáltate la compra. Si lo compraron en otro proveedor, agrégalo en Cloudflare con **Add a domain** y cambia los nameservers en ese proveedor a los que te indique Cloudflare.
2. Vuelve a **Workers & Pages** → tu proyecto → **Custom domains** → **Set up a custom domain**.
3. Agrega `www.nexoratechconsultin.net` y confirma. Repite con `nexoratechconsultin.net` (sin www).
4. Cloudflare crea los registros DNS y el certificado HTTPS automáticamente. Suele tardar de unos minutos a unas horas.

Si al final el dominio es otro, avísame: hay que cambiar la dirección en `index.html` (enlace del sitio y etiquetas para compartir).

## 4. Cómo editar el sitio después

Cada cambio que se guarda en GitHub se publica solo en 1 o 2 minutos.

- **Con Claude:** conecta GitHub a Claude (https://claude.ai/connect-github) y pide el cambio. Claude edita el repositorio y Cloudflare lo publica.
- **A mano:** en GitHub abre `index.html`, clic en el lápiz (Edit), cambia el texto y **Commit changes**.

## Pendientes antes de publicar

- Dominio: `nexoratechconsultin.net` (ya registrado).
- El correo de contacto es `informacion@nexoratechconsultin.net`. Hay que crear ese buzón (ver sección 5).

## 5. Correos corporativos (@nexoratechconsultin.net)

Opciones de menor costo:

- **Zoho Mail**: tiene un plan gratuito para pocos usuarios (usado desde la web y la app de Zoho) y planes de pago económicos por usuario si luego necesitan usar Outlook o el correo del celular. Al registrarte, Zoho te da unos registros DNS (MX, SPF, DKIM) que se agregan en Cloudflare, en **DNS** → **Records**.
- **Cloudflare Email Routing** (gratis): solo reenvía lo que llega a `informacion@...` a otro correo, por ejemplo un Gmail. No es un buzón completo y no sirve para enviar como la empresa.

Verifica los precios actuales en la página de cada proveedor antes de contratar.
