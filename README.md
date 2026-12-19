# Landing page — Diagnóstico vehicular UAGRM

Sitio estático (HTML + CSS, sin build ni dependencias).

| Archivo | Qué es |
|---|---|
| `index.html` | La landing: hero con el tutorial 3D, problema y solución, cómo funciona, funciones, descarga y panel |
| `demo-3d.html` | Copia de `../obd-3d-demo.html` con los textos pasados a Bluetooth y el zoom con la rueda desactivado (así no le roba el scroll a la página). Va embebida con un iframe |
| `assets/icon.jpg` | Ícono (el mismo del panel web) |
| (APK) | El botón «Descargar APK» abre la carpeta de Google Drive donde está el APK |

## Verla en local

Abrir `index.html` con doble clic funciona. Para probarla igual que en producción:

```bash
npx serve .
```

## El APK

El botón apunta a la carpeta compartida de Google Drive. Para publicar una versión nueva, reemplaza el APK dentro de esa carpeta; no hace falta tocar la página. Si cambia el enlace, busca `drive.google.com` en `index.html`.

## Desplegar en Vercel

**Opción A — desde la web (la más fácil)**
1. Sube el proyecto a GitHub (o solo esta carpeta).
2. En vercel.com: *Add New → Project* e importa el repositorio.
3. **Root Directory:** `landing-page` · **Framework Preset:** Other · deja vacíos el build command y el output directory.
4. Pulsa *Deploy*. Cada push a la rama principal la vuelve a publicar.

**Opción B — por consola**
```bash
cd landing-page
npx vercel          # la primera vez pregunta cuenta y nombre del proyecto
npx vercel --prod   # publica en producción
```

Netlify también sirve: arrastra la carpeta `landing-page` a app.netlify.com/drop.
