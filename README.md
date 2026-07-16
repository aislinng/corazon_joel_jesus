# El Corazón de Joel de Jesús — sitio web

## Estructura del proyecto

```
corazon-site/
├── index.html          ← estructura de la página (HTML)
├── src/
│   ├── style.css        ← toda la hoja de estilos (colores, tipografía, layout)
│   └── main.ts           ← comportamiento: menú móvil, scroll-spy, animaciones
├── public/
│   └── assets/logo.jpg   ← logo del voluntariado
├── package.json
├── tsconfig.json
└── vite.config.ts
```

## Correrlo en tu computadora

Necesitas [Node.js](https://nodejs.org) instalado (versión 18 o superior).

```bash
npm install     # instala las dependencias (solo vite y typescript)
npm run dev     # abre el sitio en http://localhost:5173 con recarga en vivo
npm run build   # genera la carpeta /dist lista para publicar
npm run preview # sirve /dist localmente para revisar el build final
```

## Nota sobre tipografías


| Uso en el manual   | Fuente del manual | Sustituto usado aquí |
|---------------------|--------------------|------------------------|
| Títulos             | Arapey             | Arapey (misma, sí es gratuita) |
| Texto / interfaz    | Codec Pro          | Quicksand |
| Acentos manuscritos | Playlist Script    | Alex Brush |


---
