# Severo Present V.09 — Marca Esencial

Marcas con Propósito. Plantilla independiente para un cliente. El PDF de cotización define el alcance: 1 dirección(es) por defecto, hasta 1 ronda(s) de ajustes; sin cantidad de aplicaciones comprometida. Guía visual esencial y archivos finales AI, PDF, SVG, PNG y JPG. La presentación web acompaña, no reemplaza automáticamente, los documentos de entrega. No contiene precios ni condiciones de cotización.

## Empezar
1. Copiar únicamente esta carpeta a la raíz de un repositorio nuevo por cliente. No subir dist, preview ni node_modules. Conservar `.pages.yml`, `.github/workflows/deploy.yml` y `public/.nojekyll`.
2. Conectar Pages CMS con ese repositorio, rama main. Editar Información y fundamentos. Cambiar nombre, descriptor, código y versión. Los capítulos iniciales son ejemplos: reemplazar los textos y cargar imágenes. En cualquier capítulo puedes añadir, eliminar, reordenar u ocultar; los campos ajenos al tipo se dejan vacíos.
3. Editar propuesta(s). En Variantes funcionales agregar o eliminar elementos en Imágenes. En Sistema tipográfico elegir el tipo correspondiente y subir una imagen/SVG por familia o composición: no hay límite fijo de dos. Los nombres pueden ir en el pie. En radar añadir atributos con valores entre 0 y 6; no se muestra lista numérica al cliente.
4. Revisar la vista local: `npm run preview` y abrir preview/index.html. El CMS no requiere ese comando para publicar. Para la entrega final, seleccionar dirección aprobada y elegir heredar (se actualiza si cambia la propuesta) o reemplazar (capítulos propios). Completar enlace de Drive si corresponde.
5. Activar solo la presentación que corresponda y desactivar Es demostración al terminar. En GitHub Settings > Pages elegir GitHub Actions. Crear variable de repositorio PUBLISH_ENABLED=true en Settings > Secrets and variables > Actions > Variables. Actions > Publicar presentaciones > Run workflow. Compartir la URL del cliente con /propuestas/ o /identidad/. Guardados posteriores disparan despliegues.

## Imágenes
Portada/composición 1920×1080, panorámica 2400×1200, horizontal 1600×1200, cuadrada 1600×1600, vertical 1440×1800, social 1200×630. WebP sRGB, 150–450 KB cuando sea posible; SVG para vectores. Las imágenes se muestran sin recorte y admiten ampliación. El CMS acepta hasta 20 MB por archivo, no es el peso recomendado. No hay botón imprimir/PDF.

## Privacidad
GitHub Pages público no es privado. Ocultar capítulos o desactivar una presentación impide que se genere su HTML, pero no protege archivos en GitHub ni recursos de public. No subir material confidencial a esta configuración. Noindex evita solicitar indexación, no restringe acceso. Para material reservado usar alojamiento autenticado y repositorio privado.

## Pruebas
`npm test` verifica rutas, modos, visibilidad, imágenes tipográficas y selección final. El CMS debe verificarse una vez conectado. Adobe Fonts conserva el kit lbv3hex.
