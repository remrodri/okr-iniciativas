# OKR Iniciativas

Aplicación web colaborativa para diseñar y priorizar iniciativas de OKR. Un facilitador define la situación actual y la deseada, recibe propuestas, depura las iniciativas y obtiene un ranking mediante el método ICE.

Está construida con React, TypeScript, Vite y Material UI. Utiliza Firebase Authentication y Cloud Firestore para la colaboración temporal, IndexedDB para recuperación local y archivos Excel para respaldar o compartir resultados.

## Funcionalidades

- Creación y recuperación de sesiones mediante códigos o QR.
- Acceso con alias neutrales y nombre privado.
- Captura, revisión, aclaración y fusión de iniciativas.
- Votación de depuración con resolución de empates.
- Evaluación ICE multiplicativa o ponderada y ranking por medianas.
- Presencia, reconexión y prevención de envíos duplicados.
- Respaldo, importación y reporte en Excel.
- Interfaz responsive desde 360 px y controles de accesibilidad.
- Expiración de datos compartidos 24 horas después de finalizar una sesión.

## Tecnologías y requisitos

- React 19, TypeScript, Vite y Material UI.
- Firebase Authentication anónima y Cloud Firestore.
- ExcelJS, QRCode, Vitest y Playwright.
- Node.js 22 o posterior y npm.
- Java 11 o posterior para los emuladores de Firebase.
- Una cuenta de Firebase para usar la colaboración real.

## Instalación local

```powershell
git clone https://github.com/TU_USUARIO/okr-iniciativas.git
cd okr-iniciativas
npm ci
Copy-Item .env.example .env.local
```

Completa `.env.local` con la configuración descrita abajo. El archivo está excluido de Git y no debe subirse. Después inicia la aplicación:

```powershell
npm run dev
```

Vite mostrará la dirección local, normalmente `http://localhost:5173`.

## Cómo crear y configurar la base de datos

La base de datos es **Cloud Firestore**. También se necesita Authentication anónima para que las reglas distingan cada navegador. No debes crear colecciones manualmente: la aplicación construye el modelo al crear la primera sesión.

### 1. Crear el proyecto Firebase

1. Abre [Firebase Console](https://console.firebase.google.com/).
2. Selecciona **Agregar proyecto**, asigna un nombre y termina el asistente.
3. Google Analytics es opcional para este prototipo.

### 2. Registrar la aplicación web

1. En **Descripción general del proyecto**, selecciona el icono web `</>`.
2. Registra una aplicación como `okr-iniciativas-web`.
3. No habilites Firebase Hosting: la publicación usa GitHub Pages.
4. Conserva el objeto `firebaseConfig` mostrado por la consola.

La configuración web identifica el proyecto, pero no sustituye las reglas de seguridad. No incluyas tokens privados de sesiones en el repositorio.

### 3. Habilitar Authentication anónima

1. Abre **Compilación > Authentication** y pulsa **Comenzar**.
2. En **Método de acceso**, habilita **Anónimo**.
3. Guarda el cambio.

Sin este proveedor la aplicación no puede crear ni recuperar sesiones.

### 4. Crear Cloud Firestore

1. Abre **Compilación > Firestore Database**.
2. Selecciona **Crear base de datos** y usa el modo de producción.
3. Escoge una región cercana a los usuarios. La ubicación no puede cambiarse después.

El proyecto utiliza la base predeterminada `(default)`. No agregues datos desde la consola ni dejes las reglas en modo de prueba.

### 5. Configurar las variables locales

Copia los valores del objeto `firebaseConfig` a `.env.local`:

```dotenv
VITE_FIREBASE_API_KEY=valor_de_apiKey
VITE_FIREBASE_AUTH_DOMAIN=valor_de_authDomain
VITE_FIREBASE_PROJECT_ID=valor_de_projectId
VITE_FIREBASE_APP_ID=valor_de_appId
VITE_FIREBASE_STORAGE_BUCKET=valor_de_storageBucket
VITE_FIREBASE_MESSAGING_SENDER_ID=valor_de_messagingSenderId
VITE_FIREBASE_USE_EMULATORS=false
VITE_FIREBASE_EMULATOR_HOST=127.0.0.1
```

Los cuatro primeros valores son obligatorios. `storageBucket` y `messagingSenderId` son opcionales para el comportamiento actual. Reinicia Vite después de cambiar estas variables.

### 6. Desplegar reglas e índices

Las reglas están en `firebase/firestore.rules` y los índices en `firebase/firestore.indexes.json`. Despliégalos con la CLI incluida en el proyecto:

```powershell
npx firebase login
npx firebase deploy --only firestore:rules,firestore:indexes --project TU_PROJECT_ID
```

Reemplaza `TU_PROJECT_ID` por el ID real, no por el nombre visible. `.firebaserc` contiene actualmente `okr-iniciativas` como proyecto predeterminado; `--project` evita desplegar por accidente en otro proyecto.

Después del despliegue, crea una sesión desde la aplicación y comprueba que aparezcan documentos en `sessions`, `sessionCodes` y `access`. Las demás subcolecciones se crean conforme avanza la dinámica.

### Modelo de datos

```text
sessions/{sessionId}
├── participants/{participantId}
├── facilitatorAccess/current
├── accessMap/{participantId}
├── private/{participantId}
├── initiatives/{initiativeId}
├── authorship/{initiativeId}
├── clarifications/{clarificationId}
├── originals/{originalId}
├── ballots/{ballotId}
├── iceRatings/{participantId}
├── results/ranking
└── audit/{auditId}

access/{opaqueTokenId}
sessionCodes/{publicCode}
healthcheck/{uid}
```

Los documentos privados, votos y evaluaciones están protegidos por las reglas. No cambies su estructura directamente en Firebase Console.

## Trabajar sin una base real

Para desarrollo y pruebas puedes usar los emuladores. Inicia Authentication en el puerto `9099` y Firestore en el `8080`:

```powershell
npm run emulators
```

En otra terminal, usa estos valores de prueba en `.env.local`:

```dotenv
VITE_FIREBASE_API_KEY=demo-key
VITE_FIREBASE_AUTH_DOMAIN=demo-okr.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=demo-okr
VITE_FIREBASE_APP_ID=demo-app
VITE_FIREBASE_USE_EMULATORS=true
VITE_FIREBASE_EMULATOR_HOST=127.0.0.1
```

Luego ejecuta `npm run dev`. Los datos son temporales y no llegan a Firebase Console.

## Comandos disponibles

| Comando | Uso |
|---|---|
| `npm run dev` | Inicia Vite. |
| `npm run build` | Verifica TypeScript y genera `dist/`. |
| `npm run preview` | Sirve la compilación localmente. |
| `npm test` | Ejecuta pruebas unitarias y de componentes. |
| `npm run test:emulators` | Prueba reglas y adaptadores con emuladores. |
| `npm run test:e2e` | Ejecuta recorridos E2E con Playwright. |
| `npm run test:a11y` | Ejecuta pruebas de accesibilidad. |
| `npm run lint` | Ejecuta ESLint. |
| `npm run emulators` | Mantiene activos Auth y Firestore locales. |

Instala el navegador de Playwright la primera vez:

```powershell
npx playwright install chromium
```

## Validación antes de publicar

```powershell
npm test
npm run lint
npm run test:emulators
npm run test:e2e
npm run build
```

Las pruebas de integración inician y detienen los emuladores automáticamente. No mantengas `npm run emulators` activo en los mismos puertos durante esa prueba.

## Publicación en GitHub Pages

El workflow `.github/workflows/deploy.yml` valida y publica al enviar cambios a `main`.

1. En GitHub abre **Settings > Pages** y usa **GitHub Actions** como fuente.
2. Abre **Settings > Secrets and variables > Actions > Variables**.
3. Crea estas variables del repositorio:
   - `VITE_FIREBASE_API_KEY`
   - `VITE_FIREBASE_AUTH_DOMAIN`
   - `VITE_FIREBASE_PROJECT_ID`
   - `VITE_FIREBASE_APP_ID`
   - `VITE_FIREBASE_STORAGE_BUCKET`
   - `VITE_FIREBASE_MESSAGING_SENDER_ID`
4. Envía los cambios a `main` y revisa **Validar y publicar GitHub Pages** en Actions.

Vite usa la ruta base `/okr-iniciativas/`. Si cambia el nombre del repositorio, actualiza `base` en `vite.config.ts`.

Las variables `VITE_*` quedan incluidas en el frontend compilado y no deben contener secretos. La seguridad depende de Authentication y las reglas desplegadas.

## Arquitectura

```text
src/
├── app/                     # Rutas, páginas, tema y composición
├── domain/                  # Reglas, cálculos y máquina de estados
├── features/                # Flujos de facilitador y participante
├── infrastructure/
│   ├── firebase/            # Sincronización remota
│   ├── browser-storage/     # Persistencia local
│   └── workbook/            # Importación y exportación Excel
└── shared/                  # Componentes reutilizables

firebase/                    # Reglas e índices de Firestore
tests/integration/firebase/  # Pruebas de reglas y adaptadores
tests/e2e/                   # Flujos completos y accesibilidad
docs/                        # Validación, demo y esquema Excel
specs/                       # Especificación, plan y tareas
```

## Documentación

- `docs/constitution.md`: principios y restricciones.
- `specs/001-sesion-priorizacion-okr/spec.md`: requisitos funcionales.
- `specs/001-sesion-priorizacion-okr/plan.md`: arquitectura y decisiones.
- `specs/001-sesion-priorizacion-okr/tasks.md`: implementación completada.
- `docs/validation-matrix.md`: evidencia por requisito.
- `docs/demo-final.md`: recorrido de demostración.
- `docs/excel-backup-schema-v1.md`: formato del respaldo Excel.

## Privacidad y seguridad

- No subas `.env.local`, claves, enlaces o QR de recuperación.
- No uses datos personales reales en demostraciones públicas.
- No registres ni compartas los tokens de acceso fuera de su destinatario.
- Al vencer el plazo de recuperación los datos quedan inaccesibles; la limpieza física es diferida y puede requerir que el facilitador reabra la aplicación.
- Este es un prototipo académico sin servidor propio; no debe presentarse como autenticación de alta seguridad para información sensible.
