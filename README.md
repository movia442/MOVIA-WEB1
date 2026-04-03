# movIA Web

Versión web de movIA - Entrena en casa con IA y guía de postura.

**Repositorio solo-frontend:** esta carpeta está pensada para ser la **raíz** de un repo Git independiente (sin app de escritorio). En Vercel importa el proyecto sin indicar subcarpeta (`web`).

## Requisitos

- Navegador moderno (Chrome, Edge, Safari) con soporte para:
  - `getUserMedia` (cámara)
  - WebAssembly
  - ES Modules

## Instalación

```bash
npm install
```

## Desarrollo

```bash
npm run dev
```

Abre http://localhost:5173 en tu navegador.

## Producción

```bash
npm run build
npm run preview
```

## Características

- **Autenticación**: Registro e inicio de sesión (datos en localStorage)
- **Perfil**: Selección de nivel (Principiante, Intermedio, Avanzado)
- **Ejercicios**: Sentadillas, Flexiones de pecho, Levantamiento de rodillas
- **Detección de pose**: MediaPipe Pose Landmarker en el navegador
- **Contador de repeticiones**: Basado en ángulos articulares
- **Progreso**: Guardado localmente

## Inicio de sesión con Google

1. Ve a [Google Cloud Console](https://console.cloud.google.com/)
2. Crea un proyecto o usa el existente (movIA)
3. **APIs y servicios** > **Credenciales** > **Crear credenciales** > **ID de cliente OAuth**
4. Tipo: **Aplicación web**
5. **Orígenes autorizados de JavaScript**: `http://localhost:5173` (y tu dominio en producción)
6. **URIs de redirección autorizados**: `http://localhost:5173` (y tu dominio en producción)
7. Copia el Client ID y créalo en `.env` (copia `.env.example` como plantilla):
   ```
   VITE_GOOGLE_CLIENT_ID=tu-client-id.apps.googleusercontent.com
   ```
8. Reinicia el servidor de desarrollo (`npm run dev`)

> **Nota:** El Client ID de "Aplicación de escritorio" no funciona en la web. Debes crear uno de tipo "Aplicación web".

## Permisos

La aplicación requiere acceso a la cámara para detectar tu postura durante los ejercicios.

## Publicar en GitHub y Vercel

1. Crea un repo vacío en GitHub (solo este contenido).
2. En la carpeta del proyecto: `git init`, `git add .`, `git commit`, `git remote add origin …`, `git push -u origin main`.
3. En [Vercel](https://vercel.com): **Import** del repo; **no** configures *Root Directory* (deja la raíz).
4. Añade en Vercel la variable `VITE_GOOGLE_CLIENT_ID` si usas Google.
