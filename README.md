# Juegos de Perik

Colección de juegos caseros publicados con GitHub Pages.

**Web:** https://perik1979-afk.github.io/juegos/

## Cómo añadir un juego

1. Crea una carpeta dentro de `juegos/` (o sube el HTML suelto):
   ```
   juegos/mi-juego/index.html
   ```
2. Añade una entrada en la lista `JUEGOS` de `index.html`:
   ```js
   { archivo: "juegos/mi-juego/index.html", emoji: "🚀", titulo: "Mi juego", desc: "Descripción corta" },
   ```
3. Haz commit y push. En 1-2 minutos el juego aparece en la portada.
- Despliegue automático activo: cada push a main se publica solo en Cloudflare.
