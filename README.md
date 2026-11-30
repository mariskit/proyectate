# Proyéctate

Aplicación móvil y web que conecta estudiantes y tutores con proyectos
interdisciplinarios. Puedes explorar proyectos, postularte a un rol, armar
equipo, mostrar los avances a la comunidad y recibir retroalimentación.

Hecha con **Expo (React Native)**. Funciona en Android, iOS y web, y usa
**Roble** como backend.

**Equipo (Grupo 6):** Jose Ballestas (@JandoBR), Daniel Gomez (@mariskit),
Nicolas Muvdi (@Muvdi1805), Francesco Rosa (@FranzeskoRCH).

---

## 📦 Entregables

Todos los entregables del proyecto están en esta carpeta de Google Drive:

### 👉 [Abrir carpeta de entregables](https://drive.google.com/drive/folders/1l8uYRTFyjhJR25v6ZJdaN3R-weZpywAY)

---

## ✨ Funcionalidades

**Explorar**
- Lista de proyectos por categoría, con búsqueda y porcentaje de afinidad
  según tus habilidades e intereses.
- Detalle del proyecto con tres pestañas:
  - **Resumen:** reto, objetivos, equipo y roles. Si no eres parte del
    proyecto, puedes elegir un rol y postularte.
  - **Avances:** el equipo publica cómo va el proyecto y todos pueden verlo.
  - **Comunidad:** cualquier usuario deja opiniones o ideas, y solo el equipo
    puede responder.
- El tablero colaborativo y el chat del equipo solo los ven el creador y los
  miembros aceptados.

**Conectar**
- Descubre personas y envía solicitudes de amistad.
- Estados: *Conectar*, *Pendiente*, *Responder* y *Amigos*.
- Lista de conexiones, solicitudes recibidas y enviadas, y mensajes directos.

**Crear**
- Publica un proyecto con categorías, roles y vacantes.

**Validar**
- Feed de la comunidad con avances, preguntas y encuestas.
- Likes, votos y compartir.
- Menú de opciones por publicación: compartir, ocultar, reportar y eliminar
  las propias.

**Perfil**
- Foto de perfil subida a Cloudinary, desde la galería, la cámara o el
  computador en web.
- Sin foto, se muestran las iniciales del nombre.
- Habilidades, intereses y estadísticas.
- Perfil público de otros usuarios.

**Espacio de trabajo del proyecto**
- Tareas, calendario de actividades, progreso y chat del equipo.
- Gestión de postulaciones: aceptar o rechazar.

---

## 🛠️ Stack

- [Expo SDK 57](https://docs.expo.dev/) · React Native 0.86 · React 19
- React Navigation 7 (stack y pestañas inferiores)
- [React Native Paper](https://callstack.github.io/react-native-paper/) (Material 3)
- [`roble-client`](https://www.npmjs.com/package/roble-client): SDK de Roble
  para autenticación y datos
- Cloudinary para subir imágenes (`expo-image-picker`)
- `expo-secure-store` para la sesión
- Jest y React Native Testing Library

---

## 🚀 Cómo correrlo

**Requisitos:** Node.js 22.13+ o 24.3+.

```bash
npm install
npm run web        # abre la app en el navegador (http://localhost:8081)
```

Otras opciones:

```bash
npm start          # servidor de desarrollo; escanea el QR con Expo Go
npm run android    # build nativo en emulador o dispositivo Android
npm run ios        # build nativo en simulador iOS
```

> Algunas librerías tienen código nativo. Si algo no funciona en Expo Go, usa
> `npm run android` o un *development build* con EAS.

### Scripts

| Comando | Descripción |
|---|---|
| `npm start` | Servidor de desarrollo (Expo Go) |
| `npm run web` | App en el navegador |
| `npm run android` / `npm run ios` | Compila y abre en la plataforma |
| `npm run build` | Exporta la versión web a `dist/` |
| `npm run lint` | ESLint |
| `npx tsc --noEmit` | Verificación de tipos |
| `npm run test:ci` | Pruebas (Jest) |

---

## 🌐 Deploy

**Web (Vercel):** `vercel.json` ya está configurado. Cada `push` a `main`
publica la app automáticamente:

- Build: `npx expo export -p web`
- Salida: `dist/`

**Android (EAS):**

```bash
npx eas-cli@latest build --profile preview --platform android   # genera un APK
```

---

## 🗂️ Estructura

```
App.tsx                  # Providers y navegación raíz
src/
  core/
    roble/               # Cliente de Roble, sesión y constantes
    cloudinary/          # Subida de imágenes
    di/                  # Contenedor de dependencias
    theme/               # Colores y tema
  features/
    auth/                # Login, registro y sesión
    explore/             # Proyectos, detalle, avances y comunidad
    social/              # Conexiones, solicitudes, mensajes y notificaciones
    community/           # Validar (feed) y retos
    create/              # Publicar proyectos
    project/             # Mis proyectos y gestión del equipo
    profile/             # Perfil propio y público
    workspace/           # Tablero, tareas, calendario y chat del equipo
    home/                # Inicio
    campus/              # Tótem del campus
  navigation/            # Stack raíz y pestañas
  ui/                    # Componentes, diálogos y avisos
```

Cada feature se divide en `domain` (modelos), `data` (repositorio contra Roble)
y `screens`.

---

## 🗄️ Base de datos (Roble)

Proyecto de Roble: `movildev_bf7ee89e6e`. La configuración está en
`src/core/roble/constants.ts`.

| Tabla | Uso |
|---|---|
| `collaborator` | Perfil del usuario: nombre, carrera y foto |
| `collaborator_skill`, `collaborator_interest` | Habilidades e intereses |
| `project`, `project_category`, `project_role` | Proyectos |
| `project_member`, `application` | Miembros y postulaciones |
| `project_task`, `project_event` | Tablero de trabajo |
| `project_post` | Avances, comentarios de la comunidad y respuestas del equipo |
| `connection_request` | Solicitudes de amistad (`pending`, `accepted` o `declined`) |
| `direct_message` | Mensajes directos |
| `validation_post` | Publicaciones del feed Validar |
| `community_challenge`, `challenge_contribution` | Retos de la comunidad |

---

## ✅ Pruebas y calidad

```bash
npm run test:ci
npx tsc --noEmit
npm run lint
```
