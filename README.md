# Capítulo IV: Product Implementation & Validation

## 4.1. Software Configuration Management

En esta sección el equipo FetuSmart presenta las decisiones y convenciones que acordó para mantener la consistencia de HelpMom durante todo el ciclo de vida. La solución está formada por cuatro productos digitales: la Landing Page, los Web Services y dos aplicaciones móviles (App Mamá en Android nativo y App Acompañante en Flutter). Cada producto tiene su propio repositorio dentro de la organización de GitHub `HelpMom-Mobile-Grupo2`.

### 4.1.1. Software Development Environment Configuration

Para colaborar en el ciclo de vida de los productos, el equipo usó las siguientes herramientas. Se priorizaron herramientas gratuitas o con licencia educativa, y todas se pueden usar desde Windows, que es el sistema operativo de los cinco integrantes.

| Actividad | Producto | Propósito de uso en el proyecto | Ruta de referencia o descarga |
| :--- | :--- | :--- | :--- |
| Project Management | Trello | Tablero de cada sprint con las columnas To Do, In Process, To Review y Done. | https://trello.com |
| Project Management | GitHub (organización) | Repositorios, Pull Requests, revisión de código e Insights de colaboración. | https://github.com/HelpMom-Mobile-Grupo2 |
| Project Management | Google Meet | Reuniones de Sprint Planning, Review y Retrospective. | https://meet.google.com |
| Requirements Management | Miro | Big Picture EventStorming y descubrimiento de bounded contexts. | https://miro.com |
| Requirements Management | Canva | Lean UX Canvas, empathy maps, user personas y journey maps. | https://www.canva.com |
| Requirements Management | GitHub Markdown | Redacción del informe, user stories y criterios de aceptación en Gherkin. | https://github.com/HelpMom-Mobile-Grupo2/helpmom-report |
| Product UX/UI Design | Figma | Wireframes, mock-ups y prototipos de la Landing Page y de las dos apps. | https://www.figma.com |
| Software Development | Android Studio | IDE de la App Mamá (Kotlin 2.2, Jetpack Compose y Material 3). | https://developer.android.com/studio |
| Software Development | Flutter SDK y Dart | Framework de la App Acompañante. | https://docs.flutter.dev/get-started/install |
| Software Development | Visual Studio Code | Editor de la Landing Page, del backend y de la app Flutter. | https://code.visualstudio.com |
| Software Development | .NET 8 SDK | Compilación y ejecución de los Web Services (ASP.NET Core). | https://dotnet.microsoft.com/download/dotnet/8.0 |
| Software Development | Node.js LTS | Ejecución y build de la Landing Page (Next.js 16, React 19 y Tailwind CSS 4). | https://nodejs.org |
| Software Development | Git | Control de versiones local. | https://git-scm.com/downloads |
| Software Testing | xUnit y Microsoft.AspNetCore.Mvc.Testing | Pruebas unitarias, de integración y de aceptación de los Web Services. | https://xunit.net |
| Software Testing | JUnit 4 y kotlinx-coroutines-test | Pruebas unitarias de reglas de dominio y ViewModels de la App Mamá. | https://developer.android.com/training/testing |
| Software Testing | flutter_test | Pruebas unitarias y de widgets de la App Acompañante. | https://docs.flutter.dev/testing |
| Software Testing | REST Client (extensión de VS Code) | Flujo manual completo de la API (`docs/prueba_manual.http`). | https://marketplace.visualstudio.com/items?itemName=humao.rest-client |
| Software Deployment | Docker | Imagen multi-stage del backend usada por Render. | https://www.docker.com/products/docker-desktop |
| Software Deployment | Render | Hosting del backend y de la base de datos PostgreSQL administrada. | https://render.com |
| Software Deployment | Vercel | Hosting de la Landing Page con despliegue automático desde `main`. | https://vercel.com |
| Software Deployment | Firebase App Distribution | Distribución de los APK de las dos apps a los testers. | https://firebase.google.com/docs/app-distribution |
| Software Documentation | Swagger / OpenAPI | Documentación navegable de los endpoints del backend. | https://helpmom-backend.onrender.com/swagger |
| Software Documentation | Structurizr | Diagramas C4 (contexto, contenedores, componentes y despliegue). | https://structurizr.com |

### 4.1.2. Source Code Management

El equipo usa GitHub como plataforma y Git como sistema de control de versiones. Los repositorios de la organización son:

| Producto | Repositorio | Contenido |
| :--- | :--- | :--- |
| Informe del proyecto | https://github.com/HelpMom-Mobile-Grupo2/helpmom-report | Informe en Markdown, con una rama por capítulo. |
| Landing Page | https://github.com/HelpMom-Mobile-Grupo2/HelpMom-LandingPage | Sitio estático en Next.js. |
| Web Services | https://github.com/HelpMom-Mobile-Grupo2/HelpMom-Backend | API REST en .NET 8, con el proyecto de pruebas `tests/BackendMoviles.Tests` (pruebas unitarias, de integración y de aceptación). |
| Mobile App Mamá | https://github.com/HelpMom-Mobile-Grupo2/AppAndroid | App nativa Android (Kotlin y Jetpack Compose). |
| Mobile App Acompañante | https://github.com/HelpMom-Mobile-Grupo2/AppFlutter | App multiplataforma en Flutter. |

**Workflow GitFlow.** Tomamos como base el modelo de Vincent Driessen (2010), con estas ramas:

- **`main`**: solo contiene versiones estables. Cada merge a `main` corresponde a un release y se etiqueta con su versión. En la Landing Page, cada push a `main` dispara el despliegue en Vercel.
- **`develop`**: rama de integración. Aquí se juntan las features terminadas antes de abrir un release.
- **Feature branches**: salen de `develop` y vuelven a `develop` por Pull Request. Convención: `feature/<descripcion-corta-en-kebab-case>`. Ejemplos reales del backend: `feature/backend-companion-complete`, `feature/render-deploy` y `feature/sos-motivo-triage-tips`.
- **Release branches**: salen de `develop` cuando el sprint está cerrado. Convención: `release/<version>`, por ejemplo `release/1.0.0`. Solo admiten correcciones menores y se mergean a `main` y a `develop`.
- **Hotfix branches**: salen de `main` para corregir errores en producción. Convención: `hotfix/<version>`, por ejemplo `hotfix/1.0.1`. Se mergean a `main` y a `develop`.
- **Informe**: el repositorio del informe usa una rama por capítulo (`chapter1` a `chapter5`) y una rama `conclusions` para las secciones finales. Así cada integrante trabaja su capítulo sin pisar el de otro.

**Semantic Versioning 2.0.0.** Los releases se nombran `MAJOR.MINOR.PATCH`. Subimos MAJOR cuando cambia el contrato de la API de forma incompatible, MINOR cuando agregamos funcionalidades compatibles y PATCH cuando solo hay correcciones. Las versiones de este ciclo son:

| Versión | Sprint | Contenido |
| :---: | :---: | :--- |
| `0.1.0` | Sprint 1 | Landing Page publicada y núcleo de dominio del backend con pruebas unitarias. |
| `0.2.0` | Sprint 2 | Backend completo desplegado en Render y primeras versiones de las dos apps. |
| `1.0.0` | Sprint 3 | Release del TB2: apps con las mejoras de usabilidad, términos y condiciones, y landing final. |

**Conventional Commits.** Los mensajes siguen el formato `<tipo>(<alcance opcional>): <descripción en imperativo>`. Los tipos que usamos son `feat`, `fix`, `docs`, `test`, `refactor`, `build`, `chore` y `style`. Por ejemplo:

- `feat(alerts): raise automatic SOS on red telemetry without duplicates within 10 minutes`
- `test(family): add API tests for partner registration, linking and roles`
- `fix(ui): agrandar a 48 dp el círculo de iniciales que abre Perfil`

Cuando el cambio necesita contexto, el commit lleva un cuerpo que explica el porqué, separado del título por una línea en blanco.

### 4.1.3. Source Code Style Guide & Conventions

En todos los lenguajes, los nombres de clases, funciones, variables, archivos y endpoints se escriben en inglés. Los textos que ve el usuario están en español porque así lo pidieron los segmentos objetivo. Para cada lenguaje adoptamos una guía de referencia:

| Lenguaje | Dónde se usa | Guía adoptada | Convenciones principales |
| :--- | :--- | :--- | :--- |
| Kotlin | App Mamá | Kotlin Coding Conventions y Android Kotlin Style Guide | Clases y composables en `PascalCase` (`HomeScreen`, `TelemetryViewModel`); funciones y variables en `camelCase`; paquetes por feature (`feature/telemetry/data`, `ui`, `domain`); un ViewModel por feature con su `UiState`. |
| Dart | App Acompañante | Effective Dart y `flutter_lints` | Archivos en `snake_case` (`alerts_bloc.dart`); clases en `PascalCase`; estado con BLoC o Cubit por feature (`AlertsBloc`, `TipsCubit`); constructores `const` donde se puede. |
| C# | Web Services | Microsoft C# Coding Conventions | Miembros públicos en `PascalCase`; métodos asíncronos con sufijo `Async`; interfaces con prefijo `I` (`IDailyTipRepository`); un handler de MediatR por caso de uso; `.editorconfig` con UTF-8 sin BOM. |
| TypeScript y React | Landing Page | Google TypeScript Style Guide | Componentes en `PascalCase` (`Navbar.tsx`, `Footer.tsx`); constantes compartidas en `src/lib/site.ts`; reglas de `eslint-config-next`. |
| HTML y CSS | Landing Page | Google HTML/CSS Style Guide | Etiquetas semánticas (`header`, `section`, `footer`); atributos ARIA (`aria-label`, `aria-expanded`); estilos con clases utilitarias de Tailwind CSS. |
| Gherkin | Criterios de aceptación y pruebas de aceptación | Gherkin Conventions for Readable Specifications | Palabras clave en inglés (`Feature`, `Scenario`, `Given`, `When`, `Then`); un escenario por regla de negocio; pasos en tercera persona y sin detalles de interfaz. |

### 4.1.4. Software Deployment Configuration

La configuración de despliegue de HelpMom se resume en los diagramas C4 elaborados en Structurizr. Primero se muestra el sistema en su contexto: la gestante y su acompañante usan HelpMom, que se apoya en GitHub para el código, en Firebase App Distribution para entregar los APK y en YouTube para alojar los videos.

![Diagrama de contexto C4 de HelpMom](./assets/Contexto-dark.png)

El diagrama de contenedores muestra los cuatro productos: la Landing Page, la App Mamá, la App Acompañante y los Web Services, que leen y escriben en la base de datos.

![Diagrama de contenedores C4 de HelpMom](./assets/Contenedores-dark.png)

Dentro de los Web Services, cada módulo tiene su controlador y su servicio, y todos acceden a la base de datos a través de los repositorios:

![Diagrama de componentes C4 de los Web Services](./assets/Componentes-dark.png)

Finalmente, el diagrama de despliegue muestra dónde corre cada contenedor en producción:

![Diagrama de despliegue C4 de HelpMom](./assets/Despliegue-dark.png)

Los pasos para desplegar cada producto a partir de su repositorio son:

**Landing Page (Vercel)**
1. Importar el repositorio `HelpMom-LandingPage` en Vercel con la cuenta de GitHub del equipo.
2. Vercel detecta Next.js y usa los comandos por defecto (`npm install` y `next build`).
3. Asignar `main` como rama de producción. Cada push a `main` genera un nuevo despliegue y cada Pull Request, una URL de vista previa.
4. Verificar el sitio en https://help-mom-landing-page.vercel.app (HTTPS automático).

**Web Services (Render)**
1. Crear en Render una base de datos **PostgreSQL** y copiar su *Internal Database URL*.
2. Crear un **Web Service** desde el repositorio `HelpMom-Backend` con runtime **Docker**. Render usa el `Dockerfile` multi-stage de la raíz: compila con `mcr.microsoft.com/dotnet/sdk:8.0` y ejecuta con `aspnet:8.0`.
3. Definir las variables de entorno `Jwt__Secret` (secreto de al menos 32 bytes) y `DATABASE_URL` (la URL interna de PostgreSQL). Render define `PORT` solo.
4. Escribir `/health` en *Health Check Path*. Al arrancar, la API aplica las migraciones de PostgreSQL y carga los tips del acompañante.
5. Verificar `https://helpmom-backend.onrender.com/health` (responde `Healthy`) y la documentación en `https://helpmom-backend.onrender.com/swagger`.

En el plan gratuito, Render suspende el servicio tras un periodo sin uso, y la primera petición puede tardar hasta unos 50 segundos. Por eso las dos apps usan un timeout de 60 segundos y muestran el aviso "Conectando con el servidor…" mientras el servidor despierta.

Para desarrollo local, el backend usa SQLite (archivo `helpmom.db`) en el puerto `61614`. Desde el emulador Android se accede como `http://10.0.2.2:61614/`.

**Mobile Applications (Firebase App Distribution)**
1. App Mamá: en Android Studio, generar el APK firmado con *Build > Generate Signed App Bundle or APK* o con `./gradlew assembleRelease`. La URL base ya apunta a Render mediante `BuildConfig.BASE_URL`.
2. App Acompañante: ejecutar `flutter build apk --release`. La URL base por defecto también es Render (`AppConfig.baseUrl`).
3. En la consola de Firebase, crear el proyecto HelpMom, registrar las dos apps Android (`com.helpmom.mother` y el paquete de la app Flutter) y subir cada APK en *App Distribution*.
4. Crear el grupo de testers, invitarlos por correo y generar el enlace de invitación. Ese enlace se coloca en la constante `FIREBASE_INVITE_URL` de la Landing Page para que el botón de descarga lleve a Firebase.

## 4.2. Landing Page & Mobile Application Implementation

La implementación se organizó en tres sprints. Las fechas de cada uno se reconstruyeron a partir de los commits de los repositorios y de las entregas del curso:

| Sprint | Inicio | Fin | Entrega asociada | Enfoque |
| :---: | :---: | :---: | :---: | :--- |
| Sprint 1 | 2026-09-22 | 2026-10-05 | TB1 | Landing Page publicada y núcleo de dominio del backend. |
| Sprint 2 | 2026-10-06 | 2026-11-12 | AV2 | Backend completo en Render y primeras versiones de las dos apps. |
| Sprint 3 | 2026-11-13 | 2026-11-29 | TB2 | Release final: usabilidad, términos, landing final y distribución. |

### 4.2.1. Sprint 1

#### 4.2.1.1. Sprint Planning 1

En la primera reunión de planificación, el equipo decidió empezar por los dos productos que el TB1 exige primero: la Landing Page desplegada y la base del backend. Las apps móviles quedaron para el Sprint 2, cuando ya existieran los endpoints.

| Sprint # | Sprint 1 |
| :--- | :--- |
| **Sprint Planning Background** | |
| Date | 2026-09-22 |
| Time | 08:00 PM |
| Location | Reunión virtual por Google Meet |
| Prepared By | Moscoso Bejar, Angelo Stephano |
| Attendees (to planning meeting) | Espinoza Cueva, Stephano Jose / Hancco Poma, Keyner Ivan / Moscoso Bejar, Angelo Stephano / Paredes Davila, Jose Adrian / Rivera Ayala, Gabriel Alejandro |
| **Sprint 0 Review Summary** | No aplica: es el primer sprint de implementación. Se parte de los artefactos entregados en AV1 (Capítulos I y II), en especial del Product Backlog y de los bounded contexts definidos. |
| **Sprint 0 Retrospective Summary** | No aplica. Como acuerdo inicial, el equipo decidió revisar cada Pull Request antes del merge y escribir los commits con Conventional Commits. |
| **Sprint Goal & User Stories** | |
| Sprint 1 Goal | **Nuestro foco** está en publicar una Landing Page que explique HelpMom a gestantes y acompañantes, y en construir el núcleo de dominio del backend (usuarios, embarazo, semáforo y triage). **Creemos que esto entrega** un primer contacto claro y confiable con el producto a los visitantes, y una base de reglas de negocio verificada al equipo de desarrollo. **Esto se confirmará cuando** la Landing Page esté disponible por HTTPS en Vercel y las pruebas unitarias del dominio pasen en verde. |
| Sprint 1 Velocity | 27 story points |
| Sum of Story Points | 27 story points (US01, US02, US04, TS01, TS03, TS06) |

#### 4.2.1.2. Aspect Leaders and Collaborators

En el Sprint 1 se trabajaron cuatro aspectos: la Landing Page, los Web Services (núcleo de dominio), las pruebas y el despliegue. A eso se suma la documentación del sprint en el informe.

| Team Member (Last Name, First Name) | GitHub Username | Landing Page | Web Services | Testing | Deployment | Informe (Sprint) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| Espinoza Cueva, Stephano Jose | Stephanoescu | L | C | - | L | C |
| Moscoso Bejar, Angelo Stephano | StephanoDang | - | L | C | - | L |
| Paredes Davila, Jose Adrian | joseadro09 | C | - | - | - | C |
| Rivera Ayala, Gabriel Alejandro | [COMPLETAR: usuario de GitHub] | - | C | L | - | C |
| Hancco Poma, Keyner Ivan | 1Kanan2 | C | - | - | C | C |

#### 4.2.1.3. Sprint Backlog 1

El objetivo del Sprint 1 fue dejar publicada la Landing Page y validar con pruebas unitarias las reglas de negocio más importantes del dominio: el cálculo de la semana gestacional y la clasificación del semáforo.

El seguimiento de las tareas se hizo en Trello. La captura del tablero se presenta en el Sprint Backlog 3 (sección 4.2.3.3), que reúne la evidencia de la entrega final.

| Sprint # | Sprint 1 | | | | | | |
| :--- | :--- | :--- | :--- | :--- | :---: | :--- | :--- |
| **User Story Id** | **User Story Title** | **Work-Item Id** | **Title** | **Description** | **Estimation (Hours)** | **Assigned To** | **Status** |
| US01 | Conocer la propuesta de valor de HelpMom | T01 | Hero y propuesta de valor | Maquetar el hero, la sección de beneficios y la navegación según el mock-up del Capítulo III. | 6 | Espinoza Cueva, Stephano Jose | Done |
| US01 | Conocer la propuesta de valor de HelpMom | T02 | Sección "Nosotros" | Agregar la descripción de la startup y del equipo. | 3 | Hancco Poma, Keyner Ivan | Done |
| US02 | Comparar los planes disponibles | T03 | Sección de planes | Mostrar los dos planes con sus beneficios y precios. | 4 | Espinoza Cueva, Stephano Jose | Done |
| US04 | Consultar preguntas frecuentes sobre seguridad | T04 | Sección FAQ | Implementar el acordeón de preguntas frecuentes y el formulario de contacto. | 4 | Paredes Davila, Jose Adrian | Done |
| — | Despliegue de la Landing Page | T05 | Publicación en Vercel | Conectar el repositorio con Vercel y verificar el HTTPS. | 2 | Espinoza Cueva, Stephano Jose | Done |
| TS01 | Registrar usuario y emitir token | T06 | Entidad User y registro | Crear la entidad `User`, el value object `EmailAddress` y los endpoints de registro e inicio de sesión con JWT. | 8 | Moscoso Bejar, Angelo Stephano | Done |
| TS03 | Calcular cronología gestacional | T07 | Edad gestacional | Calcular semanas y días desde la FUM en `PregnancyRecord`. | 4 | Moscoso Bejar, Angelo Stephano | Done |
| TS06 | Clasificar lecturas en el Sistema de Semáforo | T08 | Semáforo de salud | Clasificar FCF y temperatura en verde, amarillo o rojo. | 5 | Moscoso Bejar, Angelo Stephano | Done |
| TS06 | Clasificar lecturas en el Sistema de Semáforo | T09 | Pruebas unitarias de dominio | Escribir las cinco pruebas de `DomainTests.cs`. | 4 | Rivera Ayala, Gabriel Alejandro | Done |
| — | Documentación del sprint | T10 | Informe del Sprint 1 | Redactar las secciones 4.1 y 4.2.1 del informe. | 6 | Hancco Poma, Keyner Ivan | Done |

#### 4.2.1.4. Development Evidence for Sprint Review

En el Sprint 1 se publicó la primera versión de la Landing Page en Next.js y se creó la solución del backend en .NET 8 con Clean Architecture (capas Domain, Application, Infrastructure y Api).

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
| :--- | :---: | :---: | :--- | :--- | :---: |
| HelpMom-Mobile-Grupo2/HelpMom-LandingPage | main | `8dfb6ba` | Initial commit from Create Next App | Proyecto base de Next.js. | 02/10/2026 |
| HelpMom-Mobile-Grupo2/HelpMom-LandingPage | main | `6522da0` | feat: implement HelpMom landing page UI | Hero, beneficios, planes, FAQ y contacto. | 02/10/2026 |
| HelpMom-Mobile-Grupo2/HelpMom-Backend | main | `df4de23` | Initial HelpMom backend implementation | Solución en capas con autenticación, embarazo, telemetría simulada y triage. | 05/10/2026 |

#### 4.2.1.5. Testing Suite Evidence for Sprint Review

En el Sprint 1 se crearon las primeras pruebas unitarias del proyecto `BackendMoviles.Tests` (xUnit). Cubren las reglas de dominio de las que dependen los sprints siguientes:

| Prueba | Clase evaluada | Comportamiento validado |
| :--- | :--- | :--- |
| `EmailAddress_Create_ReturnsNormalizedValue` | `EmailAddress` | El correo se guarda en minúsculas y sin espacios. |
| `User_Create_SetsIsActiveTrue` | `User` | Un usuario recién creado queda activo. |
| `PregnancyRecord_GetGestationalAge_ComputesWeeks` | `PregnancyRecord` | La edad gestacional se calcula correctamente desde la FUM. |
| `HealthTelemetry_Semaphore_IsGreenForNormalValues` | `HealthTelemetry` | Con FCF y temperatura normales, el semáforo queda en verde. |
| `TriageAssessment_Create_TrimsGuidance` | `TriageAssessment` | La guía del triage se guarda sin espacios sobrantes. |

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
| :--- | :---: | :---: | :--- | :--- | :---: |
| HelpMom-Mobile-Grupo2/HelpMom-Backend | main | `49ec326` | feat(tests): added unit tests | Cinco pruebas unitarias de dominio en `DomainTests.cs`. | 05/10/2026 |

Commit de las pruebas en GitHub:

![Commit de pruebas unitarias](./assets/tests4.png)

Resultado de la ejecución de las pruebas:

![Resultado de las pruebas](./assets/tests3.png)

Contenido de las pruebas:

![Código de las pruebas 1](./assets/tests1.png)

![Código de las pruebas 2](./assets/tests2.png)

#### 4.2.1.6. Execution Evidence for Sprint Review

Al cierre del Sprint 1, la Landing Page quedó publicada con el hero, los beneficios, los planes, las preguntas frecuentes y el formulario de contacto.

![Landing Page al cierre del Sprint 1](./assets/landing1.png)

Video de navegación del Sprint 1: [COMPLETAR: URL del video en OneDrive o indicar "no aplica"]

#### 4.2.1.7. Services Documentation Evidence for Sprint Review

En este sprint la API se documentó con Swagger en el entorno local (`http://localhost:61614/swagger`), porque todavía no estaba desplegada. Quedaron documentados 11 endpoints:

| Módulo | Verbo y ruta | Acción |
| :--- | :--- | :--- |
| Auth | `POST /api/auth/register` | Registrar a una usuaria y devolver su token. |
| Auth | `POST /api/auth/login` | Iniciar sesión y devolver el token. |
| Pregnancy | `POST /api/pregnancy` | Registrar el embarazo con FUM y fecha probable de parto. |
| Pregnancy | `GET /api/pregnancy` | Listar los embarazos de la usuaria. |
| Pregnancy | `GET /api/pregnancy/{id}` | Ver un embarazo con su semana gestacional. |
| Pregnancy | `POST /api/pregnancy/{pregnancyId}/symptoms` | Registrar un síntoma. |
| Telemetry | `POST /api/telemetry` | Registrar una medición simulada y clasificarla en el semáforo. |
| Telemetry | `GET /api/telemetry/status` | Ver la última medición. |
| Triage | `POST /api/triage` | Iniciar una conversación con el asistente. |
| Triage | `POST /api/triage/{conversationId}/messages` | Enviar un mensaje al asistente. |
| Triage | `GET /api/triage/{conversationId}` | Ver la conversación. |

![Swagger del backend en local 1](./assets/backend1.png)

![Swagger del backend en local 2](./assets/backend2.png)

Repositorio: https://github.com/HelpMom-Mobile-Grupo2/HelpMom-Backend (commit `df4de23`).

#### 4.2.1.8. Software Deployment Evidence for Sprint Review

En el Sprint 1 se creó la cuenta del equipo en Vercel, se importó el repositorio de la Landing Page y se configuró `main` como rama de producción. El primer build terminó sin errores y Vercel asignó el certificado SSL.

![Proyecto de la Landing Page en Vercel](./assets/evidencia_1.png)

![Landing Page publicada](./assets/evidencia_2.png)

Landing Page: https://help-mom-landing-page.vercel.app

#### 4.2.1.9. Team Collaboration Insights during Sprint

En el Sprint 1 el equipo trabajó en paralelo sobre tres repositorios: el informe, la Landing Page y el backend. El reto principal fue que la Landing Page respetara el estilo visual definido en el Capítulo III mientras el backend tomaba forma a partir de los bounded contexts del Capítulo II. Lo resolvimos revisando el mock-up en Figma antes de maquetar y validando primero las reglas de dominio con pruebas unitarias, antes de exponer más endpoints.

> [COMPLETAR: captura de GitHub Insights (Contributors y Commits) de HelpMom-LandingPage y HelpMom-Backend hasta el 05/10/2026 → subir como `assets/insights-sprint1.png` y descomentar la línea de abajo]
<!-- ![Insights del Sprint 1](./assets/insights-sprint1.png) -->

---

### 4.2.2. Sprint 2

#### 4.2.2.1. Sprint Planning 2

Con la Landing Page publicada y el dominio validado, el Sprint 2 se planificó para completar el backend, desplegarlo y construir las dos apps sobre él. Fue el sprint más largo porque coincidió con la preparación del AV2.

| Sprint # | Sprint 2 |
| :--- | :--- |
| **Sprint Planning Background** | |
| Date | 2026-10-06 |
| Time | 08:00 PM |
| Location | Reunión virtual por Google Meet |
| Prepared By | Moscoso Bejar, Angelo Stephano |
| Attendees (to planning meeting) | Espinoza Cueva, Stephano Jose / Hancco Poma, Keyner Ivan / Moscoso Bejar, Angelo Stephano / Paredes Davila, Jose Adrian / Rivera Ayala, Gabriel Alejandro |
| **Sprint 1 Review Summary** | Se cumplió el Sprint Goal: la Landing Page quedó publicada en Vercel con HTTPS y las cinco pruebas de dominio pasaron. En la revisión del TB1, el docente pidió corregir algunos artefactos de los Capítulos I y II y mostrar ya las pantallas core de las apps. |
| **Sprint 1 Retrospective Summary** | Lo que funcionó: dividir el trabajo por producto y validar el dominio con pruebas antes de exponer endpoints. A mejorar: la Landing Page tenía metadatos de plantilla y enlaces del footer sin destino, y faltaba un contrato de API escrito para que las apps no adivinaran los formatos. |
| **Sprint Goal & User Stories** | |
| Sprint 2 Goal | **Nuestro foco** está en que la gestante pueda registrar su embarazo, sus síntomas y sus mediciones y avisar a su pareja, y en que el acompañante se vincule y vea un resumen seguro de cómo está ella. **Creemos que esto entrega** tranquilidad a la gestante y un rol activo al acompañante. **Esto se confirmará cuando** una gestante y su acompañante, cada uno desde su app, completen la vinculación con el código `HM-XXXX` y el acompañante responda una alerta "Pasa la Voz" contra el backend desplegado en Render. |
| Sprint 2 Velocity | 135 story points (sprint de cinco semanas y media, con tres productos en paralelo) |
| Sum of Story Points | 135 story points |

#### 4.2.2.2. Aspect Leaders and Collaborators

Los aspectos del Sprint 2 fueron los Web Services, la App Mamá (Android), la App Acompañante (Flutter), las pruebas y el despliegue en Render.

| Team Member (Last Name, First Name) | GitHub Username | Web Services | App Mamá (Android) | App Acompañante (Flutter) | Testing | Deployment |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| Espinoza Cueva, Stephano Jose | Stephanoescu | L | C | L | C | L |
| Moscoso Bejar, Angelo Stephano | StephanoDang | C | L | - | C | - |
| Paredes Davila, Jose Adrian | joseadro09 | - | C | C | - | - |
| Rivera Ayala, Gabriel Alejandro | [COMPLETAR: usuario de GitHub] | C | - | - | L | C |
| Hancco Poma, Keyner Ivan | 1Kanan2 | - | C | C | C | - |

#### 4.2.2.3. Sprint Backlog 2

El objetivo del Sprint 2 fue tener el flujo completo entre la gestante y su acompañante funcionando sobre el backend desplegado.

El seguimiento de las tareas se hizo en Trello. La captura del tablero se presenta en el Sprint Backlog 3 (sección 4.2.3.3), que reúne la evidencia de la entrega final.

| Sprint # | Sprint 2 | | | | | | |
| :--- | :--- | :--- | :--- | :--- | :---: | :--- | :--- |
| **User Story Id** | **User Story Title** | **Work-Item Id** | **Title** | **Description** | **Estimation (Hours)** | **Assigned To** | **Status** |
| TS02 / US05 / US06 / US08 | Validar token por rol, registrarse, elegir rol e iniciar sesión | T11 | Roles Mother y Partner | Registrar al acompañante con rol `Partner`, devolver el grupo familiar real en el login y restringir los endpoints por rol. | 6 | Espinoza Cueva, Stephano Jose | Done |
| TS04 / US11 / US12 / US13 | Generar código, vincularse y revocar el vínculo | T12 | Módulo Family | Invitaciones `HM-XXXX` de 24 h, unión por código y desvinculación. | 8 | Espinoza Cueva, Stephano Jose | Done |
| US30 / US20 / US34 | Registrar síntomas, ver el historial y mantener la privacidad | T13 | Embarazo y telemetría | Editar y eliminar el embarazo (solo la dueña) y exponer el historial de mediciones. | 5 | Espinoza Cueva, Stephano Jose | Done |
| TS08 / TS09 / US25 / US27 | Triage, episodios de emergencia y SOS automática | T14 | Política de emergencia | Detectar frases de alarma, crear la alerta SOS sin duplicados en 10 minutos y nombrar la señal detectada. | 8 | Espinoza Cueva, Stephano Jose | Done |
| TS07 / US45 / US42 / US44 | Resumen del acompañante y tips del día | T15 | Módulo Companion | Resumen sin valores clínicos, tres tips diarios por semana y marcar o desmarcar un tip. | 6 | Espinoza Cueva, Stephano Jose | Done |
| US47 / US48 | Enviar y confirmar "Pasa la Voz" | T16 | Módulo Alerts | Crear, listar y responder alertas rápidas. | 5 | Espinoza Cueva, Stephano Jose | Done |
| — | Persistencia y despliegue | T17 | SQLite, PostgreSQL y Docker | Migraciones para los dos proveedores, `Dockerfile` multi-stage, endpoint `/health` y despliegue en Render. | 8 | Espinoza Cueva, Stephano Jose | Done |
| — | Pruebas del backend | T18 | Suite de integración | Matriz de autorización, privacidad del acompañante, política SOS y pruebas de humo en SQLite y PostgreSQL. | 10 | Rivera Ayala, Gabriel Alejandro | Done |
| — | Documentación de la API | T19 | Swagger y contrato | Etiquetas de Swagger por módulo y contrato `docs/00_contrato_api_backend.md` para las apps. | 4 | Rivera Ayala, Gabriel Alejandro | Done |
| US05 / US08 / US12 | Registrarse, iniciar sesión y vincularse (acompañante) | T20 | Flutter: acceso y vinculación | Splash, login, registro, términos y vinculación por código o escaneo de QR. | 10 | Espinoza Cueva, Stephano Jose | Done |
| US45 / US42 / US44 / US48 | Resumen, tips y respuesta a alertas (acompañante) | T21 | Flutter: inicio, guía y alertas | Pantalla de inicio con alerta activa y semáforo, guía semanal, bandeja de alertas con caché sin conexión y perfil. | 14 | Espinoza Cueva, Stephano Jose | Done |
| US05 / US06 / US07 / US14 / US16 | Registro, FUM y semana gestacional (gestante) | T22 | Android: acceso e inicio | Login, registro, configuración del embarazo, inicio con la semana y barra inferior. | 10 | Moscoso Bejar, Angelo Stephano | Done |
| US11 / US30 / TS05 / US18 | Código QR, síntomas y mediciones (gestante) | T23 | Android: vincular y Mi Cuerpo | Generación del QR con ZXing, registro de síntomas y medición simulada con semáforo. | 10 | Moscoso Bejar, Angelo Stephano | Done |
| US47 / US25 / US26 / US23 | Pasa la Voz, SOS y asistente (gestante) | T24 | Android: alertas y asistente | Modal "Pasa la Voz", diálogo de emergencia con llamada al 106 y asistente con conversaciones anteriores. | 10 | Moscoso Bejar, Angelo Stephano | Done |
| US36 / US37 | Contenido de mi semana y guardar artículos | T25 | Android: Guía y aprendizaje | Lista y detalle adaptativos con filtro "Mi semana" y artículos guardados en Room. | 6 | Paredes Davila, Jose Adrian | Done |
| — | Pruebas de las apps | T26 | Pruebas unitarias móviles | Pruebas de ViewModels y reglas en Android, y de BLoC, Cubit y widgets en Flutter. | 8 | Hancco Poma, Keyner Ivan | Done |
| — | Documentación del sprint | T27 | Informe del Sprint 2 | Redactar la sección 4.2.2 y preparar la guía de entrevistas. | 6 | Hancco Poma, Keyner Ivan | Done |

#### 4.2.2.4. Development Evidence for Sprint Review

En el Sprint 2 se completó el backend, se desplegó en Render y se construyeron las primeras versiones de las dos apps. Estos son los commits principales de cada repositorio:

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
| :--- | :---: | :---: | :--- | :--- | :---: |
| HelpMom-Mobile-Grupo2/HelpMom-Backend | feature/backend-companion-complete | `c2915ca` | feat(auth): register partners and return real family group on login | — | 04/11/2026 |
| HelpMom-Mobile-Grupo2/HelpMom-Backend | feature/backend-companion-complete | `50f59da` | feat(family): add invitations, join, partner removal and family query | — | 04/11/2026 |
| HelpMom-Mobile-Grupo2/HelpMom-Backend | feature/backend-companion-complete | `67f7bd5` | feat(auth): restrict pregnancy, telemetry and triage endpoints to mothers | — | 04/11/2026 |
| HelpMom-Mobile-Grupo2/HelpMom-Backend | feature/backend-companion-complete | `b081911` | feat(companion): add quick alert, daily tip and tip completion domain model | — | 04/11/2026 |
| HelpMom-Mobile-Grupo2/HelpMom-Backend | feature/backend-companion-complete | `d6e6bf1` | feat(companion): add summary, quick alerts and daily tips use cases | — | 04/11/2026 |
| HelpMom-Mobile-Grupo2/HelpMom-Backend | feature/backend-companion-complete | `666a737` | feat(alerts): expose quick alert endpoints | — | 04/11/2026 |
| HelpMom-Mobile-Grupo2/HelpMom-Backend | feature/backend-companion-complete | `4949983` | feat(companion): expose summary and daily tips endpoints | — | 04/11/2026 |
| HelpMom-Mobile-Grupo2/HelpMom-Backend | feature/backend-companion-complete | `28369b5` | feat(alerts): raise automatic SOS on red telemetry without duplicates within 10 minutes | — | 04/11/2026 |
| HelpMom-Mobile-Grupo2/HelpMom-Backend | feature/backend-companion-complete | `57e3564` | feat(triage): list conversations, add colloquial emergency terms and raise SOS | — | 04/11/2026 |
| HelpMom-Mobile-Grupo2/HelpMom-Backend | feature/backend-companion-complete | `8b1fc60` | feat(telemetry): expose measurement history endpoint | — | 04/11/2026 |
| HelpMom-Mobile-Grupo2/HelpMom-Backend | feature/backend-companion-complete | `e12b189` | feat(pregnancy): expose update and delete endpoints for the owner | — | 04/11/2026 |
| HelpMom-Mobile-Grupo2/HelpMom-Backend | feature/backend-companion-complete | `f9ca0b9` | feat(persistence): add SQLite provider with initial migration and tip seed | — | 04/11/2026 |
| HelpMom-Mobile-Grupo2/HelpMom-Backend | feature/render-deploy | `0a73312` | feat(persistence): add PostgreSQL provider with DATABASE_URL support and its own migration | — | 04/11/2026 |
| HelpMom-Mobile-Grupo2/HelpMom-Backend | feature/render-deploy | `8805820` | feat(api): add anonymous /health endpoint with database check | — | 04/11/2026 |
| HelpMom-Mobile-Grupo2/HelpMom-Backend | feature/render-deploy | `1aee76f` | build: add multi-stage Dockerfile listening on PORT with 8080 fallback | — | 04/11/2026 |
| HelpMom-Mobile-Grupo2/HelpMom-Backend | feature/sos-motivo-triage-tips | `8314e1d` | feat(companion): undo tip completion, name the alarm sign in SOS alerts and match similar triage phrases | Permite desmarcar un tip, detecta señales de alarma por combinaciones de palabras y nombra la señal en la alerta SOS. | 10/11/2026 |
| HelpMom-Mobile-Grupo2/AppFlutter | main | `2a3481c` | feat(core): add api client, session store and local db | — | 06/11/2026 |
| HelpMom-Mobile-Grupo2/AppFlutter | main | `d5084f5` | feat(auth): add splash, login/register, terms and partner linking | — | 06/11/2026 |
| HelpMom-Mobile-Grupo2/AppFlutter | main | `06c47f8` | feat(companion): add home screen with active alert, status and daily mission | — | 06/11/2026 |
| HelpMom-Mobile-Grupo2/AppFlutter | main | `6909b27` | feat(alerts): add alerts inbox with refresh, offline cache and replies | — | 06/11/2026 |
| HelpMom-Mobile-Grupo2/AppFlutter | main | `1c6afdc` | feat(guide): add weekly guide with daily tips and trimester illustrations | — | 06/11/2026 |
| HelpMom-Mobile-Grupo2/AppFlutter | main | `c19db5f` | feat(profile): add profile with partner, phone, toggles, terms and logout | — | 06/11/2026 |
| HelpMom-Mobile-Grupo2/AppFlutter | main | `b5ec9c7` | feat(alerts): highlight SOS with reason and full-screen alert | — | 11/11/2026 |
| HelpMom-Mobile-Grupo2/AppFlutter | main | `3c20fdd` | style(ui): match Figma frames 4, 5 and 8 | — | 11/11/2026 |
| HelpMom-Mobile-Grupo2/AppAndroid | main | `21e0e8b` | Primer commit del proyecto | Estructura por features, navegación y pantallas de la App Mamá. | 11/11/2026 |
| HelpMom-Mobile-Grupo2/AppAndroid | fix/app-mama-completa | `d000d45` | fix(body): quitar datos falsos, usar el semáforo real y listar síntomas | — | 12/11/2026 |
| HelpMom-Mobile-Grupo2/AppAndroid | fix/app-mama-completa | `a12ab91` | fix(alerts): modal de emergencia como Dialog, mensaje opcional y Vincular ahora en 409 | — | 12/11/2026 |
| HelpMom-Mobile-Grupo2/AppAndroid | fix/app-mama-completa | `1d02c39` | feat(chat): conversaciones anteriores, chip solo en la última respuesta y bloqueo durante la emergencia | — | 12/11/2026 |
| HelpMom-Mobile-Grupo2/AppAndroid | fix/app-mama-completa | `60459d5` | feat(learning): NavigableListDetailPaneScaffold, filtro Mi semana y 9 artículos | — | 12/11/2026 |
| HelpMom-Mobile-Grupo2/HelpMom-LandingPage | main | `cca5c75` | feat: botones de descarga (Google Play / App Store), plan básico gratis y rediseño | — | 12/11/2026 |
| HelpMom-Mobile-Grupo2/HelpMom-LandingPage | main | `1440f78` | fix: landing 100% responsive | — | 12/11/2026 |

#### 4.2.2.5. Testing Suite Evidence for Sprint Review

En el Sprint 2 se amplió la suite `BackendMoviles.Tests` (xUnit con `Microsoft.AspNetCore.Mvc.Testing`) hasta 65 pruebas. Además, las dos apps incorporaron sus propias pruebas unitarias.

**Web Services**

| Archivo (`tests/BackendMoviles.Tests`) | Pruebas | Qué valida |
| :--- | :---: | :--- |
| `DomainTests.cs` | 5 | Reglas de dominio del Sprint 1. |
| `FamilyTests.cs` | 13 | Registro por rol, rol inválido (400), emisión de `HM-XXXX`, códigos vencidos, usados o inexistentes (409 y 404) y revocación del vínculo. |
| `MotherEndpointsTests.cs` | 6 | Historial de telemetría con `count`, edición y eliminación del embarazo solo por su dueña, y listado de conversaciones. |
| `CompanionTests.cs` | 14 | El resumen no expone valores clínicos, bloqueo del acompañante no vinculado, flujo de "Pasa la Voz" y tips marcados o desmarcados. |
| `EmergencyPolicyTests.cs` y `EmergencyPolicyFailureTests.cs` | 14 | SOS automática ante medición roja o triage de emergencia, sin duplicados en 10 minutos, y la medición se guarda aunque falle la alerta. |
| `ApiAuthorizationTests.cs` | 3 | 403 al usar un token de otro rol, 401 sin token, y etiquetas de Swagger. |
| `DeploymentTests.cs` | 7 | Conversión de `DATABASE_URL`, `sslmode`, selección de PostgreSQL y `/health`. |
| `EndToEndApplicationTests.cs` y `SqliteSmokeTests.cs` | 3 | Flujo completo entre bounded contexts sobre migraciones reales (`PostgreSqlSmokeTests` corre solo si existe la variable `HELPMOM_TEST_POSTGRES`). |

Las pruebas de aceptación se escribieron como escenarios Gherkin a partir de las user stories. Cada escenario está cubierto por las pruebas de integración indicadas.

```gherkin
Feature: Partner linking (US12, TS04)

  Scenario: Partner joins with a valid invitation code
    Given a mother has generated the invitation code "HM-9428"
    And the code has not expired
    When a partner sends the code "HM-9428"
    Then the partner joins the mother's family group
    And the response includes the mother's name

  Scenario: Partner uses an expired code
    Given a mother generated an invitation code more than 24 hours ago
    When a partner sends that code
    Then the API responds with status 409
```
*Cubierto por `FamilyTests.cs`.*

```gherkin
Feature: Companion summary privacy (US45, TS07)

  Scenario: Partner sees the summary without clinical values
    Given a linked partner
    And the mother registered a measurement of 140 bpm and 36.8 °C
    When the partner requests the companion summary
    Then the response shows the gestational week and the traffic light
    And the response does not include the heart rate, the temperature or the symptoms
```
*Cubierto por `CompanionTests.cs` (`Summary_DoesNotExposeClinicalValues`).*

```gherkin
Feature: Automatic SOS alert (US27, TS09)

  Scenario: Red measurement raises one SOS alert
    Given a mother with a linked partner
    When the mother registers a fetal heart rate of 190 bpm
    Then the traffic light is red
    And the partner receives one pending SOS alert

  Scenario: No duplicate SOS within 10 minutes
    Given the partner already has a pending SOS alert for a red measurement created 5 minutes ago
    When the mother registers another red measurement
    Then no new SOS alert is created
```
*Cubierto por `EmergencyPolicyTests.cs`.*

```gherkin
Feature: Quick alert "Pasa la Voz" (US47, US48)

  Scenario: Partner answers a quick alert
    Given the mother sent a "TiredOrPain" alert
    When the partner answers "OnMyWay"
    Then the alert status changes to "Responded"
    And the mother sees the answer
```
*Cubierto por `CompanionTests.cs`.*

**Mobile Applications**

| Repositorio | Archivos | Pruebas | Qué valida |
| :--- | :--- | :---: | :--- |
| AppAndroid | `DomainRulesTest.kt` | 12 | Códigos de enums, etiquetas del semáforo y de urgencia, cálculo de la FPP y del trimestre, lectura de `problem+json`, fechas y filtro de artículos por semana. |
| AppAndroid | `ViewModelsTest.kt` | 9 | El login rechaza el rol Partner, el inicio usa el embarazo guardado, la medición roja abre la emergencia y "Pasa la Voz" ofrece vincular ante un 409. |
| AppFlutter | 18 archivos en `test/` | 113 | Modelos JSON, `ApiClient`, `SessionStore`, `AuthBloc`, `AlertsBloc`, `TipsCubit`, `ProfileCubit` y widgets de inicio, guía, alertas y perfil. |

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
| :--- | :---: | :---: | :--- | :--- | :---: |
| HelpMom-Mobile-Grupo2/HelpMom-Backend | feature/backend-companion-complete | `18de516` | test(family): add API tests for partner registration, linking and roles | — | 04/11/2026 |
| HelpMom-Mobile-Grupo2/HelpMom-Backend | feature/backend-companion-complete | `211864d` | test(companion): cover summary privacy, alert flow and daily tips | — | 04/11/2026 |
| HelpMom-Mobile-Grupo2/HelpMom-Backend | feature/backend-companion-complete | `72e29b2` | test: cover emergency SOS policy, telemetry history, pregnancy edits and triage list | — | 04/11/2026 |
| HelpMom-Mobile-Grupo2/HelpMom-Backend | feature/backend-companion-complete | `5cb99cb` | test(alerts): verify telemetry and triage succeed when the SOS alert fails | — | 04/11/2026 |
| HelpMom-Mobile-Grupo2/HelpMom-Backend | feature/backend-companion-complete | `258ad0c` | test: add role authorization matrix, Swagger tags and SQLite smoke tests | — | 04/11/2026 |
| HelpMom-Mobile-Grupo2/HelpMom-Backend | feature/render-deploy | `79c1b2e` | test: cover DATABASE_URL parsing, provider selection, health and PostgreSQL smoke flow | — | 04/11/2026 |
| HelpMom-Mobile-Grupo2/AppFlutter | main | `5f4f8c1` | test(shell): initialize es date formatting for alert dates | — | 11/11/2026 |
| HelpMom-Mobile-Grupo2/AppAndroid | fix/app-mama-completa | `42ab304` | test: tests de ViewModel que compilan (Auth, Telemetry, Pasa la Voz) y reglas nuevas | — | 12/11/2026 |

#### 4.2.2.6. Execution Evidence for Sprint Review

Al cierre del Sprint 2 funcionaban los flujos principales de las dos apps contra el backend desplegado en Render: vinculación, semáforo, "Pasa la Voz", SOS automática, asistente y tips del día. Las capturas siguen a dos usuarios de prueba: Carla (gestante, App Mamá) y Jose (acompañante, App Acompañante).

##### App Mamá (Android, Kotlin y Jetpack Compose)

**Flujo 1. Términos, inicio de sesión, registro y configuración del embarazo**

<table>
  <tr>
    <td align="center"><img src="./assets/capturasdelapp/cap1mom.jpeg" width="165" alt="Términos y condiciones"/><br/><sub><b>1. Términos y condiciones</b></sub></td>
    <td align="center"><img src="./assets/capturasdelapp/cap2mom.jpeg" width="165" alt="Ingresar"/><br/><sub><b>2. Ingresar</b></sub></td>
    <td align="center"><img src="./assets/capturasdelapp/cap3mom.jpeg" width="165" alt="Crear cuenta"/><br/><sub><b>3. Crear cuenta</b></sub></td>
    <td align="center"><img src="./assets/capturasdelapp/cap4mom.jpeg" width="165" alt="Configurar embarazo"/><br/><sub><b>4. Configurar embarazo</b></sub></td>
    <td align="center"><img src="./assets/capturasdelapp/cap5mom.jpeg" width="165" alt="Selector de fecha"/><br/><sub><b>5. Fecha probable de parto</b></sub></td>
  </tr>
</table>

**Flujo 2. Vinculación con QR, inicio, perfil y guía**

<table>
  <tr>
    <td align="center"><img src="./assets/capturasdelapp/cap6mom.jpeg" width="190" alt="Vincular acompañante"/><br/><sub><b>6. Código HM-4245 y QR</b></sub></td>
    <td align="center"><img src="./assets/capturasdelapp/cap7mom.jpeg" width="190" alt="Inicio"/><br/><sub><b>7. Inicio (semana 10)</b></sub></td>
    <td align="center"><img src="./assets/capturasdelapp/cap8mom.jpeg" width="190" alt="Mi perfil"/><br/><sub><b>8. Mi perfil</b></sub></td>
    <td align="center"><img src="./assets/capturasdelapp/cap11mom.jpeg" width="190" alt="Guía y aprendizaje"/><br/><sub><b>9. Guía y aprendizaje</b></sub></td>
  </tr>
</table>

**Flujo 3. Mi Cuerpo: síntomas, medición simulada y semáforo rojo**

<table>
  <tr>
    <td align="center"><img src="./assets/capturasdelapp/cap9mom.jpeg" width="190" alt="Mi Cuerpo"/><br/><sub><b>10. Mi Cuerpo</b></sub></td>
    <td align="center"><img src="./assets/capturasdelapp/cap10mom.jpeg" width="190" alt="Registrar síntoma"/><br/><sub><b>11. Registrar síntoma</b></sub></td>
    <td align="center"><img src="./assets/capturasdelapp/cap16mom.jpeg" width="190" alt="Medición simulada"/><br/><sub><b>12. Medición simulada</b></sub></td>
    <td align="center"><img src="./assets/capturasdelapp/cap20mom.jpeg" width="190" alt="Semáforo rojo"/><br/><sub><b>13. Semáforo rojo</b></sub></td>
  </tr>
</table>

**Flujo 4. "Pasa la Voz", asistente y protocolo de seguridad**

<table>
  <tr>
    <td align="center"><img src="./assets/capturasdelapp/cap12mom.jpeg" width="165" alt="Pasa la Voz"/><br/><sub><b>14. Pasa la Voz</b></sub></td>
    <td align="center"><img src="./assets/capturasdelapp/cap13mom.jpeg" width="165" alt="Respuesta del acompañante"/><br/><sub><b>15. "Jose: Voy en camino"</b></sub></td>
    <td align="center"><img src="./assets/capturasdelapp/cap17mom.jpeg" width="165" alt="Asistente prenatal"/><br/><sub><b>16. Asistente prenatal</b></sub></td>
    <td align="center"><img src="./assets/capturasdelapp/cap18mom.jpeg" width="165" alt="Protocolo de seguridad"/><br/><sub><b>17. Protocolo de seguridad</b></sub></td>
    <td align="center"><img src="./assets/capturasdelapp/cap19mom.jpeg" width="165" alt="Historial del asistente"/><br/><sub><b>18. Historial</b></sub></td>
  </tr>
</table>

##### App Acompañante (Flutter)

**Flujo 1. Términos, acceso y vinculación**

<table>
  <tr>
    <td align="center"><img src="./assets/capturasdelapp/cap01-dad.png" width="165" alt="Términos"/><br/><sub><b>1. Términos y condiciones</b></sub></td>
    <td align="center"><img src="./assets/capturasdelapp/cap02-dad.png" width="165" alt="Ingresar"/><br/><sub><b>2. Ingresar</b></sub></td>
    <td align="center"><img src="./assets/capturasdelapp/cap03-dad.png" width="165" alt="Crear cuenta"/><br/><sub><b>3. Crear cuenta</b></sub></td>
    <td align="center"><img src="./assets/capturasdelapp/cap04-dad.png" width="165" alt="Vincular"/><br/><sub><b>4. Vincular con código o QR</b></sub></td>
    <td align="center"><img src="./assets/capturasdelapp/cap05-dad.png" width="165" alt="Vinculado"/><br/><sub><b>5. Vinculado con Carla</b></sub></td>
  </tr>
</table>

**Flujo 2. Inicio y respuesta a "Pasa la Voz"**

<table>
  <tr>
    <td align="center"><img src="./assets/capturasdelapp/cap06-dad.png" width="210" alt="Inicio"/><br/><sub><b>6. Inicio</b></sub></td>
    <td align="center"><img src="./assets/capturasdelapp/cap07-dad.png" width="210" alt="Alerta recibida"/><br/><sub><b>7. Alerta recibida</b></sub></td>
    <td align="center"><img src="./assets/capturasdelapp/cap08-dad.png" width="210" alt="Respondido"/><br/><sub><b>8. Respondido</b></sub></td>
  </tr>
</table>

**Flujo 3. SOS y estados del semáforo (sin valores clínicos)**

<table>
  <tr>
    <td align="center"><img src="./assets/capturasdelapp/cap09-dad.png" width="165" alt="Alerta SOS"/><br/><sub><b>9. Alerta SOS (106 SAMU)</b></sub></td>
    <td align="center"><img src="./assets/capturasdelapp/cap10-dad.png" width="165" alt="Respuesta SOS"/><br/><sub><b>10. Respuesta a la SOS</b></sub></td>
    <td align="center"><img src="./assets/capturasdelapp/cap11-dad.png" width="165" alt="Semáforo rojo"/><br/><sub><b>11. Semáforo rojo</b></sub></td>
    <td align="center"><img src="./assets/capturasdelapp/cap12-dad.png" width="165" alt="Semáforo verde"/><br/><sub><b>12. Semáforo verde</b></sub></td>
    <td align="center"><img src="./assets/capturasdelapp/cap13-dad.png" width="165" alt="Semáforo amarillo"/><br/><sub><b>13. Semáforo amarillo</b></sub></td>
  </tr>
</table>

Con estas capturas se comprueba el flujo entre las dos apps: Carla genera el código `HM-4245`, Jose se vincula, responde "Voy en camino" a una alerta "Pasa la Voz" y recibe la SOS automática cuando Carla escribe "sangrado abundante" en el asistente. En la app de Jose, el semáforo nunca muestra la frecuencia cardiaca fetal ni la temperatura.

Video de navegación del Sprint 2: [COMPLETAR: URL del video en OneDrive]

#### 4.2.2.7. Services Documentation Evidence for Sprint Review

En el Sprint 2 la API pasó de 11 a 26 endpoints, más `/health`. Todos están documentados en Swagger con etiquetas por módulo, y los errores se devuelven como `application/problem+json` (400, 401, 403, 404 y 409). El contrato para las apps está en [`docs/00_contrato_api_backend.md`](https://github.com/HelpMom-Mobile-Grupo2/HelpMom-Backend/blob/main/docs/00_contrato_api_backend.md).

| Módulo | Verbo y ruta | Rol | Acción |
| :--- | :--- | :---: | :--- |
| Auth | `POST /api/auth/register` | Público | Registra a una usuaria con rol `Mother` (por defecto) o `Partner` y devuelve un JWT de 60 minutos. |
| Auth | `POST /api/auth/login` | Público | Devuelve el JWT, el rol y el `familyGroupId` real. |
| Health | `GET /health` | Público | Responde `Healthy` si la API y la base de datos están disponibles. |
| Family | `POST /api/family/invitations` | Mother | Genera el código `HM-XXXX`, válido por 24 h, y anula el anterior. |
| Family | `POST /api/family/join` | Partner | Vincula al acompañante con el código. |
| Family | `DELETE /api/family/partner` | Mother | Revoca el vínculo. |
| Family | `GET /api/family` | Mother, Partner | Devuelve el grupo familiar y sus miembros. |
| Pregnancy | `POST`, `GET /api/pregnancy` | Mother | Registra y lista el embarazo con su semana gestacional. |
| Pregnancy | `GET`, `PUT`, `DELETE /api/pregnancy/{id}` | Mother (dueña) | Consulta, edita o elimina el embarazo. |
| Pregnancy | `POST /api/pregnancy/{pregnancyId}/symptoms` | Mother | Registra un síntoma con severidad 1, 2 o 3. |
| Telemetry | `POST /api/telemetry` | Mother | Registra una medición simulada y la clasifica en el semáforo. |
| Telemetry | `GET /api/telemetry/status` | Mother | Devuelve la última medición. |
| Telemetry | `GET /api/telemetry/history?count=20` | Mother | Lista las mediciones, de la más reciente a la más antigua. |
| Triage | `POST`, `GET /api/triage` | Mother | Inicia una conversación o lista las anteriores. |
| Triage | `POST /api/triage/{conversationId}/messages` | Mother | Envía un mensaje; si detecta una señal de alarma, crea la SOS. |
| Triage | `GET /api/triage/{conversationId}` | Mother | Devuelve la conversación completa. |
| Companion | `GET /api/companion/summary` | Partner | Resumen sin valores clínicos. |
| Companion | `GET /api/companion/tips/today` | Partner | Tres tips del día según la semana gestacional. |
| Companion | `POST`, `DELETE /api/companion/tips/{id}/done` | Partner | Marca o desmarca un tip. |
| Alerts | `POST /api/alerts` | Mother | Envía una alerta "Pasa la Voz" (1 antojo, 2 cansancio o dolor, 3 ven un momento, 4 SOS). |
| Alerts | `GET /api/alerts?status=pending\|all` | Mother, Partner | Lista las alertas del grupo. |
| Alerts | `POST /api/alerts/{id}/respond` | Partner | Responde la alerta (1 voy en camino, 2 te llamo ahora, 3 ya me encargué). |

El detalle de cada acción (parámetros, ejemplos de request y response) se presenta en la sección 4.2.3.7 con la versión desplegada en Render.

Repositorio: https://github.com/HelpMom-Mobile-Grupo2/HelpMom-Backend. Commits de documentación: `d349c89` (Swagger con etiquetas y respuestas tipadas), `01826b6` y `eeac814` (README y contrato para las apps), `5e2db0e` (guía de despliegue en Render).

#### 4.2.2.8. Software Deployment Evidence for Sprint Review

En el Sprint 2 se hizo el primer despliegue del backend en Render, para que las dos apps se integraran contra un servidor real desde el inicio:

1. Se creó la cuenta del equipo en Render y una base de datos PostgreSQL.
2. Se creó el Web Service desde el repositorio `HelpMom-Backend` con runtime Docker, usando el `Dockerfile` multi-stage (commit `1aee76f`).
3. Se configuraron las variables `Jwt__Secret` y `DATABASE_URL`, y el health check en `/health` (commit `8805820`).
4. Las dos apps se configuraron con la URL base `https://helpmom-backend.onrender.com/`.

> [COMPLETAR: captura del dashboard de Render con el servicio en estado "Live" → subir como `assets/render-dashboard.png` y descomentar la línea de abajo]
<!-- ![Servicio del backend en Render](./assets/render-dashboard.png) -->

La Landing Page siguió desplegándose de forma automática en Vercel con cada push a `main`. Las dos apps se probaron ejecutándolas desde Android Studio y desde Flutter contra el backend de Render.

#### 4.2.2.9. Team Collaboration Insights during Sprint

En el Sprint 2 el equipo priorizó pasar de la arquitectura del Capítulo II a una API real y desplegada. Escribir un contrato único (`00_contrato_api_backend.md`) y un archivo de prueba manual (`prueba_manual.http`) evitó desalineaciones entre el backend y las dos apps, en especial con las fechas en UTC de PostgreSQL y con los enums que viajan como números. El aprendizaje del sprint fue que la carga de commits quedó concentrada en pocos integrantes; para el Sprint 3 acordamos repartir mejor las correcciones de las apps y la documentación.

> [COMPLETAR: capturas de GitHub Insights (Contributors y Commits) de HelpMom-Backend, AppAndroid y AppFlutter entre el 06/10 y el 12/11/2026 → subir como `assets/insights-sprint2.png` y descomentar la línea de abajo]
<!-- ![Insights del Sprint 2](./assets/insights-sprint2.png) -->

---

### 4.2.3. Sprint 3

#### 4.2.3.1. Sprint Planning 3

El Sprint 3 es el sprint de release del TB2. No se agregaron módulos nuevos al backend. El trabajo se organizó en cinco frentes: el despliegue de producción del backend, la App Mamá, la App Acompañante, la arquitectura y documentación, y la difusión del producto.

| Sprint # | Sprint 3 |
| :--- | :--- |
| **Sprint Planning Background** | |
| Date | 2026-11-13 |
| Time | 08:00 PM |
| Location | Reunión virtual por Google Meet |
| Prepared By | Hancco Poma, Keyner Ivan |
| Attendees (to planning meeting) | Espinoza Cueva, Stephano Jose / Hancco Poma, Keyner Ivan / Moscoso Bejar, Angelo Stephano / Paredes Davila, Jose Adrian / Rivera Ayala, Gabriel Alejandro |
| **Sprint 2 Review Summary** | Se cumplió el Sprint Goal: el backend quedó desplegado en Render con 26 endpoints documentados en Swagger, y las dos apps completaron la vinculación, "Pasa la Voz", la SOS automática y los tips del día. En el AV2, el feedback fue que faltaba revisar la usabilidad de las apps, que los términos debían coincidir con los datos que realmente se guardan y que la landing debía incluir los videos y testimonios. |
| **Sprint 2 Retrospective Summary** | Lo que funcionó: el contrato de API escrito y las pruebas automatizadas, que permitieron cambiar el backend sin romper las apps. A mejorar: repartir mejor los commits entre los integrantes, usar siempre ramas `feature/*` y Pull Requests (algunos cambios se subieron directo a `main`) y escribir todos los mensajes de commit en inglés. |
| **Sprint Goal & User Stories** | |
| Sprint 3 Goal | **Nuestro foco** está en entregar una versión 1.0.0 de HelpMom que se pueda instalar y usar con confianza: apps más claras y accesibles, términos que reflejan lo que de verdad se guarda y una landing que muestra el producto con videos y testimonios reales. **Creemos que esto entrega** seguridad y facilidad de uso a gestantes y acompañantes, y una presentación honesta del producto a los visitantes. **Esto se confirmará cuando** las dos apps cumplan las cinco buenas prácticas de la revisión heurística del 17 de noviembre, los testers puedan instalar los APK desde Firebase App Distribution y los participantes de las entrevistas de validación completen las tareas sin ayuda. |
| Sprint 3 Velocity | 18 story points (15 tareas, 55 horas estimadas; sprint de release) |
| Sum of Story Points | 18 story points (US01, US02, US03, US04, US54, US59) |

#### 4.2.3.2. Aspect Leaders and Collaborators

Los aspectos del Sprint 3 corresponden a los cinco frentes del tablero: Backend, App Mamá (Android), App Acompañante (Flutter), Arquitectura y documentación, y Difusión.

| Team Member (Last Name, First Name) | GitHub Username | Backend | App Mamá (Android) | App Acompañante (Flutter) | Arquitectura y documentación | Difusión |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| Espinoza Cueva, Stephano Jose | Stephanoescu | L | C | L | C | L |
| Moscoso Bejar, Angelo Stephano | StephanoDang | - | L | - | C | C |
| Paredes Davila, Jose Adrian | joseadro09 | - | C | C | - | C |
| Rivera Ayala, Gabriel Alejandro | [COMPLETAR: usuario de GitHub] | C | - | - | C | C |
| Hancco Poma, Keyner Ivan | 1Kanan2 | - | C | C | L | C |

#### 4.2.3.3. Sprint Backlog 3

Para organizar el último sprint usamos un tablero de Trello con cinco columnas: Backlog del Sprint 3, To Do, In Progress, Testing / Validación y Done. Cada tarea fue una tarjeta con su descripción y un checklist de subtareas, y en el título llevaba entre corchetes el frente al que pertenecía ([Backend], [Android], [Flutter], [Doc], [Video], [Presentación]). Así pudimos ver en todo momento qué faltaba y quién avanzaba en cada parte.

En este sprint cerramos 15 tareas. Al cierre, todas las tarjetas quedaron en Done con sus checklists completos:

![Tablero de Trello del Sprint 3 con las 15 tareas en Done](./assets/trello-sprint3.png)

URL pública del tablero: [COMPLETAR: URL pública del tablero de Trello]

| Sprint # | Sprint 3 | | | | | | |
| :--- | :--- | :--- | :--- | :--- | :---: | :--- | :--- |
| **User Story Id** | **User Story Title** | **Work-Item Id** | **Title** | **Description** | **Estimation (Hours)** | **Assigned To** | **Status** |
| — | Despliegue de producción | T28 | [Backend] Desplegar API .NET 8 en Render con Swagger y /health | Checklist 3/3: servicio Docker en Render, documentación pública en `/swagger` y endpoint `/health` para monitorear la API. | 4 | Espinoza Cueva, Stephano Jose | Done |
| — | Despliegue de producción | T29 | [Backend] Evidencia de HTTPS | Verificar el certificado SSL de Render y que las dos apps solo llamen a la API por HTTPS. | 1 | Rivera Ayala, Gabriel Alejandro | Done |
| US59 | Ajustar el tamaño de texto y contraste | T30 | [Android] Arreglar pendientes de buenas prácticas | Área táctil de 48 dp, vistas de éxito, contraste de 4.5:1 y botón atrás alineado con el título. | 6 | Moscoso Bejar, Angelo Stephano | Done |
| — | Validación de la App Mamá | T31 | [Android] Validar flujo completo de la app de la mamá contra Render | Checklist 5/5: recorrer el flujo completo de la gestante contra el backend en producción. | 4 | Moscoso Bejar, Angelo Stephano | Done |
| US45 / US48 / US42 | Resumen, alertas y tips del acompañante | T32 | [Flutter] Corregir cargas infinitas en Inicio, Alertas y Guía | Checklist 5/5: las tres pantallas dejan de quedarse cargando cuando el servidor tarda en responder. | 5 | Espinoza Cueva, Stephano Jose | Done |
| US54 | Consultar y editar mi perfil | T33 | [Flutter] Mensaje de éxito al guardar el teléfono | Confirmar "Teléfono guardado" y avisar "Teléfono eliminado" al borrarlo. | 1 | Paredes Davila, Jose Adrian | Done |
| — | Distribución | T34 | [Flutter] Distribuir el APK con Firebase App Distribution | Generar el APK de release, subirlo a Firebase e invitar a los testers. | 2 | Espinoza Cueva, Stephano Jose | Done |
| — | Arquitectura | T35 | [Doc] Diagramas C4 en Structurizr DSL | Modelar las vistas de contexto, contenedores, componentes y despliegue. | 4 | Hancco Poma, Keyner Ivan | Done |
| — | Documentación | T36 | [Doc] Brief técnico de la entrega final | Resumir la arquitectura, los servicios, el despliegue y las funciones de cada app. | 2 | Hancco Poma, Keyner Ivan | Done |
| — | Documentación | T37 | [Doc] Reporte de buenas prácticas (Hit Targets, UI, Contraste, Usabilidad, SSL) | Revisar las dos apps con las cinco buenas prácticas y registrar qué cumple cada una. | 3 | Hancco Poma, Keyner Ivan | Done |
| US01 / US02 / US03 / US04 | Propuesta de valor, planes, testimonios y FAQ | T38 | [Landing] Publicar la landing con videos, testimonios y términos | Landing en Next.js con el hero, "El problema", "Cómo funciona", planes, testimonios, los dos videos y la página `/terminos`. | 8 | Espinoza Cueva, Stephano Jose | Done |
| — | Términos y privacidad | T39 | [Legal] Términos y condiciones de la landing y las apps | Alinear los términos con los datos que guarda cada app, doble consentimiento en Android y compromiso ético ACM/IEEE y CIP en Flutter. | 4 | Rivera Ayala, Gabriel Alejandro | Done |
| — | Difusión | T40 | [Video] About the Product | Grabar, editar y publicar en YouTube el video del producto. | 4 | Paredes Davila, Jose Adrian | Done |
| — | Difusión | T41 | [Video] About the Team | Grabar, editar y publicar en YouTube el video del equipo. | 4 | Moscoso Bejar, Angelo Stephano | Done |
| — | Difusión | T42 | [Presentación] Presentación final del TF | Preparar la presentación para la exposición del TB2. | 3 | Hancco Poma, Keyner Ivan | Done |

#### 4.2.3.4. Development Evidence for Sprint Review

En el Sprint 3 se cerraron las correcciones de usabilidad de las apps, los términos y la versión final de la Landing Page. El código del backend no cambió: el trabajo fue de despliegue de producción y verificación en Render (tarjeta T28).

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
| :--- | :---: | :---: | :--- | :--- | :---: |
| HelpMom-Mobile-Grupo2/AppAndroid | feat/terminos-condiciones | `bbd040b` | feat(terms): términos y condiciones completos con consentimiento de datos de salud | — | 29/11/2026 |
| HelpMom-Mobile-Grupo2/AppAndroid | fix/app-mama-completa | `fa825f8` | feat(auth): pantalla de Términos y Condiciones completa con doble consentimiento | — | 29/11/2026 |
| HelpMom-Mobile-Grupo2/AppAndroid | main | `f9d67f6` | fix(ui): pantalla de éxito tras síntoma, Pasa la Voz y configurar embarazo | — | 29/11/2026 |
| HelpMom-Mobile-Grupo2/AppAndroid | main | `5bb25cf` | fix(ui): flecha de atrás en Perfil y en el detalle de artículo | — | 29/11/2026 |
| HelpMom-Mobile-Grupo2/AppAndroid | main | `c519634` | fix(theme): mejorar contraste de textos ámbar, Pasa la Voz y secundarios | — | 29/11/2026 |
| HelpMom-Mobile-Grupo2/AppAndroid | main | `5b4f4c4` | fix(ui): agrandar a 48 dp el círculo de iniciales que abre Perfil | — | 29/11/2026 |
| HelpMom-Mobile-Grupo2/AppFlutter | main | `4e9a4f5` | feat(terms): sección de compromiso ético ACM/IEEE y CIP | — | 29/11/2026 |
| HelpMom-Mobile-Grupo2/AppFlutter | main | `8762532` | fix(profile): confirmar teléfono guardado | — | 29/11/2026 |
| HelpMom-Mobile-Grupo2/AppFlutter | main | `2f26211` | fix(profile): avisar "Teléfono eliminado" al borrar el número | — | 29/11/2026 |
| HelpMom-Mobile-Grupo2/AppFlutter | main | [COMPLETAR: commit id] | [COMPLETAR: mensaje del commit que corrige las cargas infinitas en Inicio, Alertas y Guía] | Tarjeta T32 del tablero. | [COMPLETAR: fecha] |
| HelpMom-Mobile-Grupo2/HelpMom-LandingPage | main | `aabb48e` | feat(pitch): hero con un mensaje claro | — | 29/11/2026 |
| HelpMom-Mobile-Grupo2/HelpMom-LandingPage | main | `56308b0` | feat(pitch): sección "El problema" antes de Funciones | — | 29/11/2026 |
| HelpMom-Mobile-Grupo2/HelpMom-LandingPage | main | `05ab2c6` | feat(design): sección "Cómo funciona" y apps para mamá y acompañante | — | 29/11/2026 |
| HelpMom-Mobile-Grupo2/HelpMom-LandingPage | main | `571482c` | feat(legal): página de términos y privacidad en /terminos | — | 29/11/2026 |
| HelpMom-Mobile-Grupo2/HelpMom-LandingPage | main | `d3c5f7f` | fix(links): enlaces que apuntaban a "#" | — | 29/11/2026 |
| HelpMom-Mobile-Grupo2/HelpMom-LandingPage | main | `7596de4` | fix(design): detalles visuales y accesibilidad | — | 29/11/2026 |
| HelpMom-Mobile-Grupo2/HelpMom-LandingPage | main | `854a51e` | fix(legal): datos guardados y visibles según las apps | — | 29/11/2026 |
| HelpMom-Mobile-Grupo2/HelpMom-LandingPage | main | `09e59e7` | fix(content): quitar estado de ánimo y aclarar desvinculación | — | 29/11/2026 |
| HelpMom-Mobile-Grupo2/HelpMom-LandingPage | main | `c63487d` | feat(video): About the Product en la landing | Agrega el video About the Product de YouTube. | 29/11/2026 |
| HelpMom-Mobile-Grupo2/HelpMom-LandingPage | main | `b23f19b` | feat(content): testimonios de entrevistas y dato del problema | Tres testimonios de las entrevistas y el dato de ansiedad prenatal (Salgado-Contreras et al., 2023). | 29/11/2026 |
| HelpMom-Mobile-Grupo2/HelpMom-LandingPage | main | `4529b5c` | feat(video): About the Team en la landing | Agrega el video About the Team de YouTube. | 29/11/2026 |

#### 4.2.3.5. Testing Suite Evidence for Sprint Review

En el Sprint 3 no se agregaron funcionalidades nuevas al backend, así que su suite (65 pruebas) se usa como prueba de regresión antes del release. En las apps, las correcciones de interfaz se verifican con las pruebas existentes (21 en Android y 113 en Flutter) y con una revisión manual de cada pantalla corregida.

Además, el tablero tuvo una columna **Testing / Validación** por la que pasó cada tarjeta antes de llegar a Done. Las dos pruebas de punta a punta del sprint fueron:

- **T31, App Mamá contra Render (checklist 5/5):** se recorrió el flujo completo de la gestante (cuenta y embarazo, vinculación, síntomas y medición, "Pasa la Voz" y SOS, y asistente) contra el backend en producción.
- **T32, cargas infinitas en Flutter (checklist 5/5):** se comprobó que Inicio, Alertas y Guía muestran el aviso "Conectando con el servidor…" mientras Render despierta y luego cargan los datos, en vez de quedarse cargando sin fin.

Los escenarios de aceptación de este sprint se derivan de la revisión heurística:

```gherkin
Feature: Success feedback after an action (heuristic review, 17 Nov)

  Scenario: Mother registers a symptom
    Given the mother is on the "Mi Cuerpo" screen
    When she saves a new symptom
    Then she sees a success screen confirming that the symptom was saved
    And she can go back to "Mi Cuerpo"

  Scenario: Partner saves a phone number
    Given the partner is on the profile screen
    When he saves his phone number
    Then he sees the message "Teléfono guardado"
```

```gherkin
Feature: Terms and health data consent (US34)

  Scenario: Mother cannot create an account without both consents
    Given the mother is on the terms screen
    When she accepts the terms but not the use of her health data
    Then the "Aceptar y continuar" button stays disabled
```

| Repository | Branch | Commit Id | Commit Message | Commit Message Body | Committed on (Date) |
| :--- | :---: | :---: | :--- | :--- | :---: |
| HelpMom-Mobile-Grupo2/HelpMom-Backend | main | `b3edfe2` | Merge pull request #3 from HelpMom-Mobile-Grupo2/feature/sos-motivo-triage-tips | Versión del backend sobre la que se corrió la regresión del release. | 11/11/2026 |

> [COMPLETAR: captura de la ejecución de `dotnet test`, `./gradlew test` y `flutter test` en verde → subir como `assets/tests-sprint3.png` y descomentar la línea de abajo]
<!-- ![Pruebas del Sprint 3 en verde](./assets/tests-sprint3.png) -->

#### 4.2.3.6. Execution Evidence for Sprint Review

Al cierre del Sprint 3, las dos apps funcionan contra el backend de Render con las correcciones de usabilidad aplicadas. En la App Acompañante, Inicio, Alertas y Guía ya no se quedan cargando cuando el servidor tarda en despertar. La Landing Page muestra el producto con videos, testimonios y una página de términos y privacidad.

**Landing Page (versión final)**

> [COMPLETAR: capturas de https://help-mom-landing-page.vercel.app → subir como `assets/s3-landing-hero.png`, `assets/s3-landing-videos.png` y `assets/s3-landing-terminos.png`, y descomentar las líneas de abajo]
<!-- ![Hero y sección "El problema"](./assets/s3-landing-hero.png) -->
<!-- ![Videos y testimonios](./assets/s3-landing-videos.png) -->
<!-- ![Página de términos y privacidad](./assets/s3-landing-terminos.png) -->

**App Mamá: mejoras del Sprint 3**

> [COMPLETAR: capturas desde el celular → subir como `assets/capturasdelapp/s3-mom-terminos.png` (doble consentimiento), `s3-mom-exito.png` (pantalla de éxito tras registrar un síntoma) y `s3-mom-perfil.png` (flecha atrás y avatar de 48 dp), y descomentar la tabla de abajo]
<!--
<table>
  <tr>
    <td align="center"><img src="./assets/capturasdelapp/s3-mom-terminos.png" width="190" alt="Términos con doble consentimiento"/><br/><sub><b>Términos con doble consentimiento</b></sub></td>
    <td align="center"><img src="./assets/capturasdelapp/s3-mom-exito.png" width="190" alt="Pantalla de éxito"/><br/><sub><b>Pantalla de éxito</b></sub></td>
    <td align="center"><img src="./assets/capturasdelapp/s3-mom-perfil.png" width="190" alt="Perfil con flecha atrás"/><br/><sub><b>Perfil con flecha atrás</b></sub></td>
  </tr>
</table>
-->

**App Acompañante: mejoras del Sprint 3**

> [COMPLETAR: capturas → subir como `assets/capturasdelapp/s3-dad-etica.png` (compromiso ético en los términos) y `s3-dad-telefono.png` (aviso "Teléfono guardado"), y descomentar la tabla de abajo]
<!--
<table>
  <tr>
    <td align="center"><img src="./assets/capturasdelapp/s3-dad-etica.png" width="190" alt="Compromiso ético"/><br/><sub><b>Compromiso ético ACM/IEEE y CIP</b></sub></td>
    <td align="center"><img src="./assets/capturasdelapp/s3-dad-telefono.png" width="190" alt="Teléfono guardado"/><br/><sub><b>"Teléfono guardado"</b></sub></td>
  </tr>
</table>
-->

Video de navegación del Sprint 3 (Landing Page y las dos apps): [COMPLETAR: URL del video en OneDrive]

#### 4.2.3.7. Services Documentation Evidence for Sprint Review

En el Sprint 3, la documentación de los Web Services se publicó junto con el despliegue en Render. Swagger está disponible en https://helpmom-backend.onrender.com/swagger y la API mantiene los 26 endpoints del Sprint 2, más `/health`. Todas las rutas usan JSON en camelCase y, salvo registro, inicio de sesión y `/health`, requieren el header `Authorization: Bearer <token>`.

A continuación se detallan las acciones principales, con parámetros y ejemplos de respuesta:

| Endpoint | Verbo | Sintaxis de llamada | Parámetros | Ejemplo de response |
| :--- | :---: | :--- | :--- | :--- |
| Registro | POST | `/api/auth/register` | Body: `email`, `fullName`, `password` (10 a 128 caracteres), `role` opcional (`"Mother"` o `"Partner"`). | `201` con `{ "user": {...}, "familyGroupId": "guid", "role": "Mother", "accessToken": "eyJ..." }` |
| Inicio de sesión | POST | `/api/auth/login` | Body: `email`, `password`. | `200` con la misma estructura. `401` si las credenciales no son válidas. |
| Generar invitación | POST | `/api/family/invitations` | Sin body (rol Mother). | `201` con `{ "code": "HM-9428", "expiresAt": "2026-11-05T16:30:00+00:00" }` |
| Vincularse | POST | `/api/family/join` | Body: `{ "code": "HM-9428" }` (rol Partner). | `200` con `{ "familyGroupId": "guid", "motherName": "Daniela Gómez" }`. `409` si el código venció o ya se usó. |
| Registrar embarazo | POST | `/api/pregnancy` | Body: `lastMenstrualPeriod` y `dueDate` (como máximo 308 días después de la FUM). | `201` con `gestationalWeeks` y `gestationalDays` calculados. |
| Registrar síntoma | POST | `/api/pregnancy/{pregnancyId}/symptoms` | Ruta: `pregnancyId`. Body: `description`, `severity` (1, 2 o 3), `occurredAt` opcional. | `201` con el síntoma registrado. |
| Registrar medición | POST | `/api/telemetry` | Body: `fetalHeartRateBpm` (30 a 250) y `temperatureCelsius` (30 a 45). | `201` con `healthLight` (1 verde, 2 amarillo, 3 rojo) y `healthSummary`. |
| Historial | GET | `/api/telemetry/history?count=20` | Query: `count` de 1 a 500. | `200` con la lista de mediciones. |
| Mensaje al asistente | POST | `/api/triage/{conversationId}/messages` | Ruta: `conversationId`. Body: `{ "content": "texto" }`. | `200` con los mensajes, `urgency` (1, 2 o 3) y `guidance`. |
| Resumen del acompañante | GET | `/api/companion/summary` | Sin parámetros (rol Partner). | `200` con exactamente `motherName`, `gestationalWeeks`, `gestationalDays`, `healthLight`, `healthSummary` y `measuredAt`. |
| Tips del día | GET | `/api/companion/tips/today` | Sin parámetros (rol Partner). | `200` con tres tips `{ "id", "title", "body", "done" }`. |
| Enviar "Pasa la Voz" | POST | `/api/alerts` | Body: `type` (1 a 4) y `message` opcional (hasta 500 caracteres). | `201` con la alerta en estado `1` (pendiente). `409` si no hay acompañante. |
| Responder alerta | POST | `/api/alerts/{id}/respond` | Ruta: `id`. Body: `{ "response": 1 }` (1 voy en camino, 2 te llamo ahora, 3 ya me encargué). | `200` con la alerta en estado `2` (respondida). |

Ejemplo de interacción con datos de muestra: cuando la gestante registra una medición de 140 lpm y 36.8 °C, Swagger devuelve un semáforo verde y un mensaje tranquilo. Cuando el acompañante pide su resumen, recibe la semana y el color del semáforo, pero no los valores:

```json
// POST /api/telemetry (201 Created)
{
  "id": "a18b2...",
  "motherUserId": "7f310...",
  "fetalHeartRateBpm": 140,
  "temperatureCelsius": 36.8,
  "measuredAt": "2026-11-03T01:00:00+00:00",
  "healthLight": 1,
  "healthSummary": "Valores dentro del rango de referencia simulado."
}

// GET /api/companion/summary (200 OK)
{
  "motherName": "Daniela Gómez",
  "gestationalWeeks": 25,
  "gestationalDays": 1,
  "healthLight": 1,
  "healthSummary": "Valores dentro del rango de referencia simulado.",
  "measuredAt": "2026-11-03T01:00:00+00:00"
}
```

Si el acompañante intenta llamar a `GET /api/telemetry/status`, la API responde `403 Forbidden`. Ese límite es el que protege la privacidad clínica de la gestante.

> [COMPLETAR: capturas de Swagger en producción (lista de endpoints y una ejecución con "Try it out", por ejemplo `POST /api/telemetry`) → subir como `assets/swagger-prod-1.png` y `assets/swagger-prod-2.png`, y descomentar las líneas de abajo]
<!-- ![Swagger en Render: lista de endpoints](./assets/swagger-prod-1.png) -->
<!-- ![Swagger en Render: ejecución de un endpoint](./assets/swagger-prod-2.png) -->

Repositorio: https://github.com/HelpMom-Mobile-Grupo2/HelpMom-Backend. Commit de documentación del sprint: `8314e1d` (actualiza el contrato con el nuevo `DELETE /api/companion/tips/{id}/done` y las señales de alarma por combinaciones de palabras).

#### 4.2.3.8. Software Deployment Evidence for Sprint Review

Durante el Sprint 3 se hicieron estas actividades de despliegue:

1. **Web Services (tarjeta T28, checklist 3/3):** se dejó el despliegue de producción de la API .NET 8 en Render, con la documentación pública en `/swagger` y el endpoint `/health` para monitorearla, que responde `Healthy`. También se dejó evidencia de que toda la comunicación usa HTTPS, con el certificado SSL que Render asigna al dominio `helpmom-backend.onrender.com` (tarjeta T29).
2. **Landing Page:** cada uno de los 14 commits del sprint generó un despliegue automático en Vercel desde `main`. La versión final incluye los videos de YouTube incrustados y la página `/terminos`.
3. **App Acompañante (tarjeta T34):** se generó el APK de release con `flutter build apk --release`, se subió a Firebase App Distribution y se invitó a los testers por correo.
4. **App Mamá:** se validó contra el backend de producción (tarjeta T31). [COMPLETAR: si también se subió su APK a Firebase, indicarlo aquí; si no, generar el APK con `./gradlew assembleRelease` y subirlo]
5. El enlace de invitación de Firebase se coloca en la constante `FIREBASE_INVITE_URL` de la Landing Page para que el botón "Descargar" lleve a Firebase.

> [COMPLETAR: capturas de Vercel (lista de despliegues del 29/11), de Firebase App Distribution (la app con su versión y los testers) y de Render con el candado HTTPS → subir como `assets/vercel-sprint3.png`, `assets/firebase-app-distribution.png` y `assets/render-health.png`, y descomentar las líneas de abajo]
<!-- ![Despliegues en Vercel del Sprint 3](./assets/vercel-sprint3.png) -->
<!-- ![Apps en Firebase App Distribution](./assets/firebase-app-distribution.png) -->
<!-- ![Health check del backend en Render](./assets/render-health.png) -->

| Producto | URL |
| :--- | :--- |
| Landing Page | https://help-mom-landing-page.vercel.app |
| Web Services | https://helpmom-backend.onrender.com |
| Documentación de la API | https://helpmom-backend.onrender.com/swagger |
| Apps móviles (Firebase App Distribution) | [COMPLETAR: enlace de invitación de Firebase] |

#### 4.2.3.9. Team Collaboration Insights during Sprint

En el Sprint 3 el equipo trabajó en cinco frentes a la vez: backend, App Mamá, App Acompañante, arquitectura y documentación, y difusión. El tablero de Trello fue la referencia común: cada tarjeta tenía su checklist, y pasaba por la columna Testing / Validación antes de llegar a Done. El reporte de buenas prácticas ordenó el trabajo de las apps: cada punto pendiente se convirtió en una tarjeta, y antes del release se verificó que cada corrección estuviera hecha. Al cierre, las 15 tarjetas quedaron en Done con sus checklists completos. También se revisaron juntos los términos de la landing y de las apps para que dijeran lo mismo.

> [COMPLETAR: capturas de GitHub Insights (Contributors y Commits) de AppAndroid, AppFlutter, HelpMom-LandingPage y helpmom-report del 13/11 al 29/11/2026 → subir como `assets/insights-sprint3.png` y descomentar la línea de abajo]
<!-- ![Insights del Sprint 3](./assets/insights-sprint3.png) -->

---

## 4.3. Validation Interviews

### 4.3.1. Diseño de Entrevistas

Las entrevistas de validación buscan comprobar si las personas de cada segmento entienden la propuesta de HelpMom en la Landing Page y si pueden completar las tareas principales de su app sin ayuda. Cada sesión dura entre 15 y 20 minutos, se graba con el consentimiento del participante y tiene tres partes:

1. **Landing Page (5 min):** el participante navega libremente por https://help-mom-landing-page.vercel.app y responde las preguntas sobre la propuesta de valor.
2. **App (10 min):** el participante usa la app de su segmento, instalada desde Firebase App Distribution en un celular físico, y realiza los user flows indicados. El entrevistador solo observa y toma nota de dónde se detiene o duda.
3. **Cierre (5 min):** preguntas de percepción general.

#### Segmento 1: Madres gestantes (18 a 35 años)

**User flows a validar en la App Mamá:**

1. Crear una cuenta, aceptar los términos y configurar el embarazo con la FUM.
2. Generar el código de vinculación para su pareja.
3. Registrar un síntoma y una medición simulada, e interpretar el color del semáforo.
4. Enviar un "Pasa la Voz" y ver la respuesta de su pareja.
5. Hacer una consulta al asistente.

**Preguntas:**

1. Al ver la parte superior de la Landing Page, ¿qué entiendes que hace HelpMom y para quién es?
2. ¿El dato sobre ansiedad en el embarazo y los testimonios te parecieron cercanos a tu experiencia?
3. ¿Entiendes la diferencia entre el Plan Básico (gratis) y el Plan Cuidado Integral? ¿Cuál elegirías?
4. ¿Te queda claro qué datos guarda la app y qué puede ver tu pareja?
5. ¿Te fue fácil configurar tu embarazo? ¿Hubo algún paso en el que dudaste?
6. Al registrar la medición, ¿qué entendiste del color del semáforo? ¿Prefieres el color o los números?
7. ¿Usarías "Pasa la Voz" en tu día a día? ¿Qué otro aviso te gustaría tener?
8. ¿Qué te pareció la respuesta del asistente? ¿Te dio confianza saber que no reemplaza a tu obstetra?
9. ¿Hubo algún botón o texto que no entendieras o que no hiciera lo que esperabas?
10. ¿Recomendarías HelpMom a otra gestante? ¿Qué cambiarías primero?

#### Segmento 2: Parejas y acompañantes (18 a 40 años)

**User flows a validar en la App Acompañante:**

1. Crear una cuenta y vincularse con el código `HM-XXXX` o escaneando el QR.
2. Revisar la semana del embarazo y el semáforo en el inicio.
3. Recibir una alerta "Pasa la Voz" y responderla.
4. Revisar y marcar los tips del día.
5. Recibir una alerta SOS y encontrar el botón para llamar al 106.

**Preguntas:**

1. Al ver la Landing Page, ¿sientes que HelpMom también está pensado para ti o solo para la gestante?
2. ¿Te quedó claro qué hace la app del acompañante antes de descargarla?
3. ¿Fue sencillo vincularte con tu pareja? ¿Preferiste el código o el QR?
4. Al ver el semáforo, ¿entendiste cómo está tu pareja sin ver datos médicos? ¿Te parece bien ese límite de privacidad?
5. ¿Qué tan rápido entendiste qué hacer cuando llegó la alerta "Pasa la Voz"?
6. ¿Los tips del día te parecieron útiles y fáciles de aplicar?
7. Ante la alerta SOS, ¿supiste qué hacer? ¿Te dio tranquilidad tener el botón de llamada?
8. ¿Hubo algún texto, botón o pantalla que te confundiera?
9. ¿Pagarías o regalarías el Plan Cuidado Integral? ¿Por qué?
10. ¿Qué agregarías para sentirte más involucrado durante el embarazo?

### 4.3.2. Registro de Entrevistas

Se realizarán entre 3 y 5 entrevistas por segmento. Cada fila se completa después de la sesión con los datos del participante, una captura del video y el enlace al video completo en el OneDrive del curso.

> [COMPLETAR: llenar las tablas con los datos de cada entrevista y subir las capturas como `assets/validacion-s1-e1.png`, `assets/validacion-s1-e2.png`, etc.]

**Segmento 1: Madres gestantes**

| # | Nombres y apellidos | Edad | Distrito | Captura | Video (OneDrive) | Inicio y duración | Resumen |
| :-: | :--- | :-: | :--- | :--- | :--- | :--- | :--- |
| 1 | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR: mm:ss – mm:ss] | [COMPLETAR: qué entendió de la landing, qué tareas completó, dónde dudó y qué propuso] |
| 2 | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| 3 | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |

**Segmento 2: Parejas y acompañantes**

| # | Nombres y apellidos | Edad | Distrito | Captura | Video (OneDrive) | Inicio y duración | Resumen |
| :-: | :--- | :-: | :--- | :--- | :--- | :--- | :--- |
| 1 | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR: mm:ss – mm:ss] | [COMPLETAR] |
| 2 | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |
| 3 | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |

### 4.3.3. Evaluaciones según heurísticas

La evaluación sigue el formato del Anexo E del enunciado. En apps de salud se recomienda combinar la evaluación experta con heurísticas y las pruebas con usuarios reales, porque cada método encuentra problemas distintos (Alduhailan et al., 2025; Sharma & Kumar, 2025). Por eso se presentan tres evaluaciones: la de la Landing Page hecha por el equipo en el AV2, la revisión de las dos apps del 17 de noviembre y la que se completará con los resultados de las sesiones de validación.

#### Evaluación 1: Landing Page (AV2)

**UX Heuristics & Principles Evaluation**
**Usability – Inclusive Design – Information Architecture**

| Campo | Valor |
| :--- | :--- |
| CARRERA | Ingeniería de Software |
| CURSO | 1ACC0238 Aplicaciones para Dispositivos Móviles |
| NRC | 13984 |
| PROFESOR | Quevedo Velasco, David Gerardo |
| AUDITOR | FetuSmart (Hancco Poma, Keyner Ivan) |
| CLIENTE(S) | Equipo FetuSmart (evaluación experta) |
| SITE A EVALUAR | Landing Page de HelpMom (https://help-mom-landing-page.vercel.app) |

**Tareas evaluadas:**

1. Entender la propuesta de valor desde el hero.
2. Explorar las funcionalidades principales.
3. Comparar los planes.
4. Resolver dudas en las preguntas frecuentes.
5. Enviar un mensaje de contacto.
6. Usar la navegación y los enlaces legales del footer.

**Tareas no incluidas:** el pago de un plan (no hay pasarela conectada) y la descarga de las apps (los APK aún no estaban distribuidos en el AV2).

**Escala de severidad:** 1 problema superficial, 2 problema menor, 3 problema mayor, 4 problema muy grave.

**Tabla resumen** (la última columna indica cómo quedó cada problema al cierre del Sprint 3):

| # | Problema | Severidad | Heurística / principio violado | Estado en el Sprint 3 |
| :-: | :--- | :-: | :--- | :--- |
| 1 | El título de la pestaña y la meta descripción eran los de la plantilla ("Create Next App"). | 3 | Usability: Consistencia y estándares | Corregido (`cca5c75`): el título es "HelpMom — Que tu pareja sepa cuándo lo necesitas". |
| 2 | Los enlaces "Términos y condiciones", "Política de privacidad" y "Ayuda" del footer apuntaban a "#". | 3 | Information Architecture: Is it findable? | Corregido (`d3c5f7f`, `571482c`): llevan a `/terminos`, `/terminos#privacidad` y `/#contacto`. |
| 3 | No había un aviso claro de que HelpMom no reemplaza la atención médica. | 3 | Usability: Ayuda y documentación | Corregido (`571482c`, `854a51e`): la página `/terminos` aclara que HelpMom no reemplaza al médico ni es un servicio de emergencias, y detalla los datos que guarda cada app. |
| 4 | El formulario de contacto no validaba el correo antes de enviar. | 2 | Usability: Prevención de errores | Corregido: los campos usan `type="email"` y `required`. |
| 5 | No había un acceso directo para descargar las apps. | 2 | Usability: Flexibilidad y eficiencia de uso | Corregido (`cca5c75`): sección "Descargar" con botón hacia Firebase App Distribution. |
| 6 | Los términos técnicos ("Monitoreo IoT", "Triage inteligente") podían intimidar a una gestante. | 2 | Usability: Coincidencia entre el sistema y el mundo real | Corregido (`aabb48e`, `05ab2c6`): el hero y "Cómo funciona" explican el producto en lenguaje cotidiano. |
| 7 | Los planes no aclaraban si el cobro era inmediato. | 2 | Usability: Prevención de errores | Corregido (`cca5c75`): el Plan Básico es gratis y se indica que se puede mejorar cuando se quiera. |
| 8 | Algunos textos grises no llegaban al contraste mínimo de 4.5:1. | 1 | Inclusive Design: Proporciona experiencias comparables | Corregido (`7596de4`): el rosa de textos y botones pasó a `#bb3a62` (5.4:1 sobre blanco). |
| 9 | Botones de llamada a la acción con estilos distintos entre secciones. | 2 | Usability: Consistencia y estándares | Mejorado en el rediseño (`cca5c75`); se volverá a revisar en las sesiones de validación. |
| 10 | El menú no resalta la sección activa al hacer scroll. | 1 | Information Architecture: Is it findable? | Pendiente (severidad baja). |

**Descripción de problemas (severidad 3):**

**Problema #1: Metadatos de plantilla en la pestaña del navegador.** Severidad: 3. Heurística violada: Usability, consistencia y estándares. Al abrir o compartir la landing, el título que aparecía era "Create Next App", lo que resta confianza en un producto de salud. *Recomendación:* configurar `title` y `description` en `layout.tsx` con el nombre y la propuesta de HelpMom.

**Problema #2: Enlaces legales sin destino.** Severidad: 3. Heurística violada: Information Architecture, is it findable? Un producto que guarda datos de salud no puede tener la política de privacidad inaccesible. *Recomendación:* crear la página de términos y privacidad y enlazarla desde el footer y desde el registro de las apps.

**Problema #3: Falta de aviso médico.** Severidad: 3. Heurística violada: Usability, ayuda y documentación. Una gestante podría pensar que el asistente reemplaza a su obstetra. *Recomendación:* explicar en los términos y en la landing que HelpMom acompaña pero no diagnostica.

#### Evaluación 2: Apps móviles (revisión del 17 de noviembre)

| Campo | Valor |
| :--- | :--- |
| AUDITOR | FetuSmart (Hancco Poma, Keyner Ivan) |
| CLIENTE(S) | Equipo FetuSmart (evaluación experta) |
| APPS A EVALUAR | App Mamá (Android) y App Acompañante (Flutter) |

La revisión se hizo con cinco buenas prácticas tomadas de las guías de Material Design, Apple Human Interface Guidelines y WCAG 2.1:

| # | Buena práctica | Criterio |
| :-: | :--- | :--- |
| 1 | Hit targets | Áreas táctiles de al menos 48 dp (Android) o 44 pt (iOS). |
| 2 | UI Design | Vista o mensaje de éxito después de cada acción importante. |
| 3 | Contraste de colores | Relación de contraste de al menos 4.5:1 para texto normal (WCAG 2.1). |
| 4 | Usabilidad | Botón atrás alineado con el título de la pantalla. |
| 5 | Security | Comunicación con el backend solo por HTTPS. |

**Resultado del 17 de noviembre y estado al cierre del Sprint 3:**

| # | Problema | Severidad | Heurística / principio violado | App | Estado en el Sprint 3 |
| :-: | :--- | :-: | :--- | :--- | :--- |
| 1 | No había vista de éxito después de registrar un síntoma, enviar "Pasa la Voz" o configurar el embarazo. | 3 | Usability: Visibilidad del estado del sistema | Android | Corregido (`f9d67f6`). |
| 2 | El círculo de iniciales que abre el Perfil medía 40 dp. | 2 | Inclusive Design: Proporciona experiencias comparables | Android | Corregido (`5b4f4c4`): ahora mide 48 dp. |
| 3 | Tres combinaciones de color (textos ámbar, "Pasa la Voz" y textos secundarios) no llegaban a 4.5:1. | 2 | Inclusive Design: Proporciona experiencias comparables | Android | Corregido (`c519634`). |
| 4 | En tres pantallas la flecha de atrás no estaba alineada con el título o faltaba. | 2 | Usability: Consistencia y estándares | Android | Corregido (`5bb25cf`). |
| 5 | Al guardar o borrar el teléfono en el perfil no aparecía ninguna confirmación. | 2 | Usability: Visibilidad del estado del sistema | Flutter | Corregido (`8762532`, `2f26211`). |

El 17 de noviembre, la App Acompañante cumplía 4 de las 5 prácticas (la vista de éxito estaba parcial) y la App Mamá cumplía 1 de 5 (HTTPS), con 3 parciales y 1 pendiente. Al cierre del Sprint 3, las dos apps cumplen las cinco.

> [COMPLETAR: una captura "antes y después" de cada corrección → subir como `assets/heuristica-antes-despues.png` y descomentar la línea de abajo]
<!-- ![Antes y después de las correcciones](./assets/heuristica-antes-despues.png) -->

#### Evaluación 3: Sesiones de validación con usuarios

Esta evaluación se completa con lo observado en las entrevistas de la sección 4.3.2, usando el mismo formato y la misma escala de severidad.

| Campo | Valor |
| :--- | :--- |
| AUDITOR | FetuSmart |
| CLIENTE(S) | [COMPLETAR: nombres de los participantes de las sesiones] |
| SITE Y APPS A EVALUAR | Landing Page, App Mamá (Android) y App Acompañante (Flutter), versión 1.0.0 |

**Tareas evaluadas:** las de la sección 4.3.1 para cada segmento.

**Tareas no incluidas:** el pago de planes (sin pasarela), la conexión con un sensor físico (las mediciones son simuladas) y el uso en iOS.

| # | Problema | Severidad | Heurística / principio violado | Participante(s) |
| :-: | :--- | :-: | :--- | :--- |
| 1 | [COMPLETAR] | [COMPLETAR] | [COMPLETAR: Usability, Inclusive Design o Information Architecture] | [COMPLETAR] |
| 2 | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] | [COMPLETAR] |

Por cada problema se agrega su descripción, una captura y la recomendación, igual que en la Evaluación 1.
