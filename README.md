# JO Editing Lounge

Sitio estático de JO Editing Lounge, preparado para GitHub Pages. Incluye el perfil del fundador, servicios, el video de Katana Ink Studio y el formulario de contacto.

## Publicar sin instalar programas

1. Crea un repositorio en GitHub (por ejemplo, `jo-editing-lounge`). Para usar GitHub Pages con una cuenta gratuita, utiliza un repositorio público.
2. Extrae este ZIP. Sube **el contenido** de esta carpeta al repositorio mediante **Add file → Upload files**, manteniendo la carpeta `assets`. No subas el ZIP como único archivo: `index.html` debe quedar en la raíz.
3. Guarda con **Commit changes** en la rama `main`.
4. Ve a **Settings → Pages → Build and deployment**.
5. En **Source** selecciona **Deploy from a branch**, y después **main** y **/(root)**. Pulsa **Save**.
6. GitHub mostrará la dirección cuando termine la publicación. Su formato habitual es `https://TU-USUARIO.github.io/jo-editing-lounge/`.

## Contacto

El formulario está dirigido a **joeditinglounge@gmail.com** mediante FormSubmit. El destino de la página de agradecimiento se adapta automáticamente al dominio y a la carpeta donde publiques. Prueba el formulario desde el sitio publicado (no desde un archivo local). Si FormSubmit envía un mensaje de activación, confírmalo desde Gmail. La activación y la entrega al correo no se han verificado desde este paquete.

## Editar después

Modifica `index.html` para cambiar textos, diseño y formulario; `gracias.html` para el agradecimiento, y `assets/` para imágenes y video. Guarda los cambios en `main`: GitHub Pages actualizará la página.

## Archivos

- `index.html`: página principal y estilos.
- `gracias.html`: confirmación posterior al formulario.
- `assets/`: logotipo, miniaturas y video completo (versión web comprimida).
- `.nojekyll`: indica que el contenido se sirve como archivos estáticos.

No hace falta instalar dependencias ni ejecutar un proceso de compilación.

La página publicada anteriormente en ChatGPT Sites permanece sin cambios. Esta copia no se sincroniza automáticamente con ella: los cambios futuros deben realizarse en el repositorio que utilices.

El contenido audiovisual y la identidad de JO Editing Lounge se incluyen para su publicación por su propietario; no se concede una licencia abierta de reutilización.
