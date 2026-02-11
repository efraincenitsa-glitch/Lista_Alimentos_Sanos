# Alimentos aptos (diabetes) — Selección y guardado

Aplicación web estática de una sola página para **seleccionar** frutas, verduras/legumbres y carnes/pescados aptos para personas con diabetes. 
Guarda automáticamente la selección en `localStorage`, permite **copiar** la lista y **limpiar** la selección. Incluye **iconos** listos para **añadir a la pantalla de inicio del iPhone**.

> **Aviso**: Esta es una guía general, no constituye consejo médico. Ajusta porciones y alimentos con tu profesional de salud. La **toronja** puede interactuar con ciertos medicamentos.

## Uso local

1. Clona o descarga este repositorio.
2. Abre `index.html` en tu navegador (doble clic es suficiente).
3. Marca los alimentos; se guardan automáticamente en tu dispositivo.

## Publicar en GitHub Pages

1. Sube estos archivos a un repositorio en GitHub.
2. Ve a **Settings → Pages** y en **Build and deployment** selecciona:
   - **Source**: *Deploy from a branch*
   - **Branch**: `main` / carpeta `/root` (o `/`)
3. Guarda. Tu sitio quedará publicado en `https://<tu-usuario>.github.io/<tu-repo>/`.
4. En iPhone (Safari) abre esa URL → **Compartir** → **Añadir a pantalla de inicio**.

## Estructura

```
index.html
manifest.json
apple-touch-icon-180x180.png
apple-touch-icon-1024x1024.png
icon-512.png
```

## Licencia

MIT © 2026 José Efraín Aguilar Sánchez
