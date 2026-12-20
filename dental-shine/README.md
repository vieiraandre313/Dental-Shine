# Dental Shine: landing page

Sitio estático en HTML, CSS y JavaScript, sin dependencias ni paso de compilación. Está listo para publicarse en **Cloudflare Pages**.

```
dental-shine/
├─ brief-dental-shine.md   ← información del negocio recopilada
└─ site/                   ← carpeta que se publica
   ├─ index.html
   ├─ 404.html
   ├─ _headers             ← caché y cabeceras de seguridad (Cloudflare)
   ├─ robots.txt
   ├─ sitemap.xml
   └─ assets/
      ├─ css/styles.css
      ├─ js/main.js
      └─ img/favicon.svg
```

## Ver en local

```powershell
npx serve site
```

## Publicar en Cloudflare Pages

**Opción A, sin Git:** en Cloudflare ve a Workers & Pages → Create → Pages → *Upload assets* y sube la carpeta `site`.

**Opción B, con Wrangler:**
```powershell
npx wrangler pages deploy site --project-name dentalshine
```

**Opción C, con Git:** conecta el repositorio, deja vacío el *Build command* y pon `dental-shine/site` como *Build output directory*.

## Antes de publicar

1. **Dominio:** reemplaza `https://dentalshine.pages.dev/` en `index.html` (canonical, og:url, JSON-LD), `robots.txt` y `sitemap.xml`.
2. **WhatsApp:** el sitio usa **953 803 912**, el número de la bio de Instagram para citas. Para cambiarlo, busca `51953803912` en `index.html` y edita `WHATSAPP` en `assets/js/main.js`. El teléfono para llamadas es `989 629 626`.
3. **Fotos:** todas las imágenes son reales y salen de la página de Facebook del consultorio. Están recortadas y optimizadas en `assets/img/fotos/` (JPEG de 30 a 100 KB). Son publicaciones de 2020: si el cliente tiene fotos más recientes, de Instagram o de una sesión nueva, conviene reemplazarlas con el mismo nombre de archivo.
4. **Equipo:** confirma que los especialistas Julio Godos (endodoncia), Ricardo Orellana (cirugía) y Carolin Valles (odontopediatría) siguen en el consultorio. Confirma también la especialidad del Dr. Juan Cabanillas y si hay fotos individuales de él y de la Dra. Fernanda Príncipe.
5. **Casos clínicos:** confirma que los pacientes de los antes y después autorizaron su uso en la web, no solo en redes sociales.
6. **Logo:** el logotipo es una recreación en SVG y tipografía. Si el cliente entrega el original vectorial, reemplázalo en el header y el footer.

## Notas técnicas
- Las tipografías son Fraunces (títulos), Plus Jakarta Sans (texto) y Dancing Script (solo el logotipo, cargada con el subconjunto mínimo de letras).
- El formulario no guarda datos: arma el mensaje y abre WhatsApp. No necesita servidor.
- El SEO incluye title, description, Open Graph, datos estructurados `Dentist` (schema.org), sitemap y encabezados jerárquicos.
- En accesibilidad: enlace "saltar al contenido", foco visible, etiquetas ARIA, contraste AA en botones y texto, y respeto de `prefers-reduced-motion`.
