# Conclusiones

## Conclusiones y recomendaciones

### Conclusiones

**Sobre el problema planteado.** En el Capítulo I formulamos el problema así: ¿cómo podríamos lograr que las madres gestantes y sus acompañantes vivan el embarazo con menos incertidumbre? La evidencia confirma que el problema es real: en un centro de salud de Lima, el 69.9 % de las gestantes evaluadas presentó ansiedad prenatal (Salgado-Contreras et al., 2023). Además, los estudios recientes muestran que las intervenciones móviles pueden reducir la ansiedad y el estrés durante el embarazo (Park et al., 2025; Kim et al., 2026) y que también conviene atender al padre o acompañante (Teague et al., 2025). HelpMom responde a ambos lados del problema con dos apps conectadas: la App Mamá para la gestante y la App Acompañante para su pareja.

**Sobre los supuestos.** Algunos supuestos del Lean UX cambiaron al implementar:

- Supusimos un **sensor IoT** que enviaría mediciones reales. Para el MVP las mediciones son **simuladas**: la gestante ingresa la frecuencia cardiaca fetal y la temperatura, y el semáforo las clasifica. La integración con hardware real queda para una siguiente versión.
- Supusimos un **asistente con IA generativa**. El asistente actual usa **reglas de triage** (palabras clave y combinaciones de palabras) que detectan nueve señales de alarma. Preferimos asegurar primero la detección de emergencias, que era el mayor riesgo identificado, antes de conectar un modelo de lenguaje.
- Supusimos que el acompañante necesitaba ver el estado del bebé. Confirmamos que se le puede dar tranquilidad **sin mostrarle datos clínicos**: ve la semana, el color del semáforo y un mensaje general, nunca las mediciones, los síntomas ni las conversaciones.
- Eliminamos el **"estado de ánimo"** de la landing y de los términos porque la app no lo registra. Preferimos prometer solo lo que el producto hace.

**Sobre las hipótesis.** El producto ya implementa las funcionalidades de las cinco hipótesis. Su validación se mide en las entrevistas de la sección 4.3 y, a futuro, con datos de uso reales:

| Hipótesis | Funcionalidad implementada | Cómo se valida | Resultado |
| :--- | :--- | :--- | :--- |
| H1. Asistente 24/7 | Asistente con historial de conversaciones y detección de señales de alarma. | Entrevistas de validación y, con usuarias reales, número de consultas por semana. | [COMPLETAR tras las entrevistas] |
| H2. Semáforo | Medición simulada clasificada en verde, amarillo o rojo con un mensaje en lenguaje sencillo. | Pregunta 6 del Segmento 1 (¿color o números?). | [COMPLETAR tras las entrevistas] |
| H3. Guía diaria | Tres tips del día según la semana gestacional, que se pueden marcar como realizados. | Pregunta 6 del Segmento 2 y tips marcados por semana. | [COMPLETAR tras las entrevistas] |
| H4. Pasa la Voz | Alertas de un toque con respuesta del acompañante ("voy en camino", "te llamo ahora", "ya me encargué"). | User flow 4 del Segmento 1 y flow 3 del Segmento 2, midiendo el tiempo de respuesta. | [COMPLETAR tras las entrevistas] |
| H5. Triage | Protocolo de seguridad con llamada al 106 y alerta SOS automática al acompañante. | Pregunta 7 del Segmento 2 y escenario simulado de emergencia. | [COMPLETAR tras las entrevistas] |

**Sobre el proceso de ingeniería.** Trabajar con Domain-Driven Design nos ayudó a separar los módulos del backend (Family, Pregnancy, Telemetry, Triage, Companion y Alerts) y a que cada app consuma solo lo que su rol necesita. Escribir el contrato de la API antes de construir las apps evitó la mayoría de errores de integración. Las 65 pruebas del backend nos dieron confianza para cambiarlo sin romper las apps. La revisión heurística del 17 de noviembre, junto con las entrevistas con usuarios, mostró que evaluar la usabilidad no puede quedar para el final (Sharma & Kumar, 2025; Alduhailan et al., 2025).

### Recomendaciones

Para el roadmap de los productos de HelpMom recomendamos, en este orden:

1. **Completar la validación con usuarios** y medir H1 a H5 con métricas de uso reales.
2. **Internacionalización:** pasar los textos de las apps y de la landing a archivos de recursos (`strings.xml`, ARB y diccionarios de Next.js), con inglés (en_US) como idioma por defecto y español latinoamericano (es_419).
3. **Notificaciones push** con Firebase Cloud Messaging en lugar de consultar las alertas cada cierto tiempo, para que "Pasa la Voz" y la SOS lleguen al instante.
4. **Asistente con IA generativa**, manteniendo el triage por reglas antes de cada respuesta del modelo (Spike SP05).
5. **Sensor IoT real**, después de validar los umbrales del semáforo con un profesional de salud (Spikes SP02 y SP03).
6. **Publicación en tiendas:** Google Play para las dos apps y App Store para la versión iOS de la App Acompañante, que ya es multiplataforma.
7. **Pagos** del Plan Cuidado Integral con una pasarela local.
8. En el proceso: usar siempre ramas `feature/*` con Pull Request y repartir mejor los commits entre todos los integrantes.

## Video App Validation

En esta sección se documenta la validación de las aplicaciones con usuarios de los dos segmentos. Las apps se distribuyeron a los participantes mediante **Firebase App Distribution**, se instalaron en sus propios celulares y se evaluaron con el formato del Anexo E (ver sección 4.3.3). El video consolida las sesiones: cada entrevista incluye un título con el nombre del participante, su segmento y la fecha.

> [COMPLETAR: captura de un cuadro del video → subir como `assets/video-app-validation.png` y descomentar la línea de abajo]
<!-- ![Video App Validation](./assets/video-app-validation.png) -->

| Dato | Valor |
| :--- | :--- |
| Nombre del archivo | `upc-pre-202620-1acc0238-13984-fetusmart-validation-tb2.mp4` |
| URL (OneDrive) | [COMPLETAR] |
| Duración | [COMPLETAR: mm:ss] |

## Video About the Product

El video About the Product está dirigido a los visitantes de la Landing Page que quieren entender qué es HelpMom y cómo los ayuda. Resume el problema de la ansiedad durante el embarazo, muestra las dos apps en uso (la de la gestante y la de su acompañante) y explica los planes. Mantiene el tono cálido y tranquilo del producto e incluye testimonios de participantes de las entrevistas. El video está incrustado en la sección "Videos" de la Landing Page.

> [COMPLETAR: captura de un cuadro del video → subir como `assets/video-about-the-product.png` y descomentar la línea de abajo]
<!-- ![Video About the Product](./assets/video-about-the-product.png) -->

| Dato | Valor |
| :--- | :--- |
| Nombre del archivo | `upc-pre-202620-1acc0238-13984-fetusmart-about-the-product-tb2.mp4` |
| URL (OneDrive) | [COMPLETAR] |
| URL (YouTube) | https://youtu.be/byt8gBcuR3w |
| Duración | [COMPLETAR: entre 1 y 2 minutos] |

## Video About the Team

El video About the Team resume cómo trabajó el equipo FetuSmart durante el ciclo: las sesiones de planificación, el diseño en Figma, la implementación de las apps y del backend, y la validación. Incluye narración en off del proceso y el testimonio de cada integrante sobre las actividades que realizó y el desarrollo del Student Outcome. También está incrustado en la Landing Page.

> [COMPLETAR: captura de un cuadro del video → subir como `assets/video-about-the-team.png` y descomentar la línea de abajo]
<!-- ![Video About the Team](./assets/video-about-the-team.png) -->

| Sección | Inicio (hh:mm:ss) |
| :--- | :---: |
| Presentación del equipo y de HelpMom | [COMPLETAR] |
| Proceso de trabajo y retrospectiva | [COMPLETAR] |
| Testimonio de Espinoza Cueva, Stephano Jose | [COMPLETAR] |
| Testimonio de Hancco Poma, Keyner Ivan | [COMPLETAR] |
| Testimonio de Moscoso Bejar, Angelo Stephano | [COMPLETAR] |
| Testimonio de Paredes Davila, Jose Adrian | [COMPLETAR] |
| Testimonio de Rivera Ayala, Gabriel Alejandro | [COMPLETAR] |
| Cierre | [COMPLETAR] |

| Dato | Valor |
| :--- | :--- |
| Nombre del archivo | `upc-pre-202620-1acc0238-13984-fetusmart-about-the-team-tb2.mp4` |
| URL (Microsoft Stream / OneDrive) | [COMPLETAR] |
| URL (YouTube) | https://youtu.be/bWgQ2mivwBs |
| Duración | [COMPLETAR] |

# Glosario

| Término | Definición |
| :--- | :--- |
| a11y | Abreviatura de *accessibility*. Prácticas para que el producto pueda ser usado por personas con distintas capacidades. |
| API REST | Interfaz que expone recursos mediante URLs y verbos HTTP (GET, POST, PUT, DELETE). Los Web Services de HelpMom son una API REST. |
| APK | Archivo de instalación de una app Android. |
| ARCO | Derechos de Acceso, Rectificación, Cancelación y Oposición sobre los datos personales (Ley N.° 29733 del Perú). |
| Bounded Context | En DDD, límite dentro del cual un modelo de dominio y su lenguaje tienen un significado único. |
| C4 Model | Forma de diagramar la arquitectura en niveles: contexto, contenedores, componentes y código. |
| Clean Architecture | Organización del código en capas (Domain, Application, Infrastructure y Api) donde el dominio no depende de la infraestructura. |
| Conventional Commits | Convención para escribir mensajes de commit con un tipo (`feat`, `fix`, `docs`…) y una descripción. |
| DDD (Domain-Driven Design) | Enfoque de diseño que organiza el software alrededor del dominio del negocio y de su lenguaje. |
| Endpoint | Dirección de la API que atiende una acción concreta, por ejemplo `POST /api/alerts`. |
| FCF | Frecuencia cardiaca fetal, en latidos por minuto. |
| Firebase App Distribution | Servicio de Google para entregar versiones de prueba de una app a un grupo de testers. |
| FPP | Fecha probable de parto. |
| FUM | Fecha de la última menstruación. Se usa para calcular la semana de gestación. |
| Gherkin | Lenguaje para escribir escenarios de aceptación con la estructura Given, When y Then. |
| GitFlow | Modelo de ramas con `main`, `develop`, `feature/*`, `release/*` y `hotfix/*`. |
| Heurística | Principio general de usabilidad que se usa para evaluar una interfaz, por ejemplo "visibilidad del estado del sistema". |
| i18n | Abreviatura de *internationalization*. Preparar el producto para mostrarse en varios idiomas. |
| JWT (JSON Web Token) | Token firmado que identifica a la usuaria y su rol en cada petición a la API. En HelpMom dura 60 minutos. |
| Jetpack Compose | Framework declarativo de Google para construir interfaces nativas en Android con Kotlin. |
| Flutter | Framework de Google para construir apps multiplataforma con Dart. |
| Landing Page | Sitio web que presenta el producto a los visitantes. |
| Modo Compañero | Experiencia del acompañante: ve un resumen del embarazo sin datos clínicos, recibe alertas y tips. |
| OpenAPI / Swagger | Especificación y herramienta para documentar una API REST y probarla desde el navegador. |
| Pasa la Voz | Alerta rápida de un toque con la que la gestante avisa a su pareja que necesita algo (antojo, cansancio o dolor, "ven un momento"). |
| Semáforo | Indicador de color (verde, amarillo o rojo) que resume el resultado de una medición sin mostrar números al acompañante. |
| Semantic Versioning | Convención para numerar versiones como `MAJOR.MINOR.PATCH`. |
| SOS | Alerta urgente al acompañante. Se crea de forma automática cuando una medición sale en rojo o el triage detecta una señal de alarma. |
| Sprint | Iteración de trabajo con un objetivo y una duración fija. |
| Story Point | Unidad relativa para estimar el esfuerzo de una user story. |
| Triage | Clasificación de la urgencia de un mensaje: autocuidado, contactar al equipo de salud o emergencia. |
| Velocity | Cantidad de story points que el equipo puede completar en un sprint. |
| WCAG 2.1 | Pautas de accesibilidad web del W3C. Exigen, por ejemplo, un contraste de al menos 4.5:1 en el texto normal. |

# Bibliografía

Las referencias se organizan según las categorías del Anexo G del enunciado. Los artículos marcados con (*) son los papers de fuentes académicas Q1 o Q2 publicados en los últimos dos años: dos del dominio del problema y dos sobre técnicas aplicadas en el desarrollo de las aplicaciones móviles.

## Dominio de negocio

Kim, J.-I., Lee, J. Y., & Park, S.-H. (2026). Evaluating the effectiveness of digital interventions for stress management in pregnant women: Systematic review and meta-analysis. *JMIR mHealth and uHealth, 14*, e66267. https://doi.org/10.2196/66267

(*) Park, S., Cho, H. Y., Park, J. Y., Chung, K., & Jhung, K. (2025). Development and evaluation of a mindfulness-based mobile intervention for perinatal mental health: Randomized controlled trial. *Journal of Medical Internet Research, 27*, e56601. https://doi.org/10.2196/56601

Salgado-Contreras, R. M., Torres-Chauca, M. L., Salazar-Campos, R. M., Bolívar-Renón, J. L., Quispe-Alosilla, Y., & Chilipio-Chiclla, M. A. (2023). Nivel de ansiedad según el trimestre del embarazo en un establecimiento de salud de atención primaria. *Ginecología y Obstetricia de México, 91*(7), 469–478.

(*) Teague, S. J., Shatte, A. B. R., Fuller-Tyszkiewicz, M., & Hutchinson, D. M. (2025). Mobile app-based intervention for paternal perinatal depression, anxiety, and stress: A randomised controlled trial. *Journal of Affective Disorders, 382*, 325–335. https://doi.org/10.1016/j.jad.2025.04.075

## Métodos y técnicas de ingeniería de software

(*) Alduhailan, H. W., Alshamari, M. A., & Wahsheh, H. A. M. (2025). A comprehensive comparison and evaluation of AI-powered healthcare mobile applications' usability. *Healthcare, 13*(15), 1829. https://doi.org/10.3390/healthcare13151829

Brown, S. (s.f.). *The C4 model for visualising software architecture*. https://c4model.com

Conventional Commits. (s.f.). *Conventional Commits 1.0.0*. https://www.conventionalcommits.org/en/v1.0.0/

Driessen, V. (2010). *A successful Git branching model*. https://nvie.com/posts/a-successful-git-branching-model/

Evans, E. (2003). *Domain-driven design: Tackling complexity in the heart of software*. Addison-Wesley.

Galavi, Z., Norouzi, S., & Khajouei, R. (2024). Heuristics used for evaluating the usability of mobile health applications: A systematic literature review. *Digital Health, 10*. https://doi.org/10.1177/20552076241253539

Gothelf, J., & Seiden, J. (2021). *Lean UX: Designing great products with agile teams* (3.ª ed.). O'Reilly Media.

Nielsen, J. (2024). *10 usability heuristics for user interface design*. Nielsen Norman Group. https://www.nngroup.com/articles/ten-usability-heuristics/

Preston-Werner, T. (s.f.). *Semantic Versioning 2.0.0*. https://semver.org

Schwaber, K., & Sutherland, J. (2020). *The Scrum Guide*. https://scrumguides.org

(*) Sharma, S., & Kumar, B. A. (2025). A systematic review of user-based usability testing practices in self-care mHealth apps. *Digital Health, 11*. https://doi.org/10.1177/20552076251374184

World Wide Web Consortium. (2018). *Web Content Accessibility Guidelines (WCAG) 2.1*. https://www.w3.org/TR/WCAG21/

## Lenguajes, frameworks y herramientas

Android Developers. (s.f.). *Jetpack Compose*. https://developer.android.com/compose

Android Developers. (s.f.). *Guide to app architecture*. https://developer.android.com/topic/architecture

Cucumber. (s.f.). *Gherkin reference*. https://cucumber.io/docs/gherkin/reference/

Dart. (s.f.). *Effective Dart*. https://dart.dev/effective-dart

Firebase. (s.f.). *Firebase App Distribution*. https://firebase.google.com/docs/app-distribution

Flutter. (s.f.). *Flutter documentation*. https://docs.flutter.dev

Google. (s.f.). *Google HTML/CSS style guide*. https://google.github.io/styleguide/htmlcssguide.html

Google. (s.f.). *Google TypeScript style guide*. https://google.github.io/styleguide/tsguide.html

Kotlin. (s.f.). *Coding conventions*. https://kotlinlang.org/docs/coding-conventions.html

Microsoft. (s.f.). *ASP.NET Core documentation*. https://learn.microsoft.com/aspnet/core

Microsoft. (s.f.). *Common C# code conventions*. https://learn.microsoft.com/dotnet/csharp/fundamentals/coding-style/coding-conventions

OpenAPI Initiative. (2021). *OpenAPI Specification v3.1.0*. https://spec.openapis.org/oas/v3.1.0

Render. (s.f.). *Render documentation*. https://render.com/docs

Structurizr. (s.f.). *Structurizr documentation*. https://docs.structurizr.com

Vercel. (s.f.). *Next.js documentation*. https://nextjs.org/docs

# Anexos

## Anexo A. Videos de Exposiciones

| Entrega | Video de exposición | Enlace |
| :--- | :--- | :--- |
| AV1 | `upc-pre-202620-1acc0238-13984-fetusmart-expo-av1.mp4` | [COMPLETAR] |
| TB1 | `upc-pre-202620-1acc0238-13984-fetusmart-expo-tb1.mp4` | [COMPLETAR] |
| AV2 | `upc-pre-202620-1acc0238-13984-fetusmart-expo-av2.mp4` | [COMPLETAR] |
| TB2 | `upc-pre-202620-1acc0238-13984-fetusmart-expo-tb2.mp4` | [COMPLETAR] |

## Anexo B. Ética y responsabilidad profesional

Los términos y condiciones de HelpMom están disponibles en tres lugares:

- **Landing Page:** en la página https://help-mom-landing-page.vercel.app/terminos, enlazada desde el footer ("Términos y condiciones" y "Política de privacidad").
- **App Mamá:** antes de crear la cuenta, la gestante debe marcar dos casillas: una para aceptar los términos y otra para el uso de sus datos de salud. Sin las dos, el botón "Aceptar y continuar" no se habilita.
- **App Acompañante:** antes de crear la cuenta, con una sección de compromiso ético.

Al redactarlos aplicamos los principios del Código de Ética de Ingeniería de Software de ACM/IEEE y del Código de Ética del Colegio de Ingenieros del Perú:

| Principio | Cómo se aplica en HelpMom |
| :--- | :--- |
| Interés público | Los términos aclaran que HelpMom no reemplaza al médico ni es un servicio de emergencias. Ante una señal de alarma, la app indica llamar al 106. |
| Cliente y usuario | Solo se guardan los datos que la app necesita. El acompañante nunca ve las mediciones, los síntomas ni las conversaciones de la gestante. |
| Producto | Los términos y la landing describen lo que el producto hace hoy. Por eso se aclaró que las mediciones son simuladas y se quitó "estado de ánimo", que la app no registra. |
| Juicio profesional | El asistente no diagnostica: orienta y, ante una señal de alarma, deriva a atención médica. |
| Privacidad | La gestante puede desvincular a su acompañante en cualquier momento, y los derechos ARCO se ejercen escribiendo al correo del equipo. |
| Transparencia del proceso | El proceso de ingeniería es visible en los repositorios públicos de GitHub, con commits, Pull Requests y este informe. |

## Anexo C. Internacionalización y accesibilidad

**Accesibilidad (a11y)**

| Producto | Medidas aplicadas |
| :--- | :--- |
| Landing Page | Etiquetas semánticas, atributos ARIA (`aria-label` en enlaces e íconos, `aria-expanded` en el menú y en las preguntas frecuentes), contraste de 5.4:1 en el color principal, áreas de clic de al menos 44 px en el footer y `lang="es"` en el documento. |
| App Mamá | Áreas táctiles de 48 dp, contraste de 4.5:1 en textos ámbar y secundarios, vista de éxito tras cada acción y flecha atrás alineada con el título. |
| App Acompañante | Áreas táctiles de 48 dp, mensajes de confirmación y avisos claros cuando no hay conexión o el servidor está despertando. |

**Internacionalización (i18n)**

| Producto | Estado |
| :--- | :--- |
| Landing Page | Textos en español latinoamericano (es_419). [COMPLETAR: versión en inglés (en_US) como idioma por defecto] |
| Web Services | Los mensajes de error (`detail` de `problem+json`) están en español. Los nombres de endpoints, campos y enums están en inglés. [COMPLETAR: mensajes en en_US por defecto] |
| App Mamá y App Acompañante | Textos en español latinoamericano (es_419). [COMPLETAR: recursos en en_US como idioma por defecto] |

## Anexo D. Repositorios y productos desplegados

| Producto | Repositorio | Despliegue |
| :--- | :--- | :--- |
| Informe | https://github.com/HelpMom-Mobile-Grupo2/helpmom-report | — |
| Landing Page | https://github.com/HelpMom-Mobile-Grupo2/HelpMom-LandingPage | https://help-mom-landing-page.vercel.app |
| Web Services | https://github.com/HelpMom-Mobile-Grupo2/HelpMom-Backend | https://helpmom-backend.onrender.com/swagger |
| App Mamá (Android) | https://github.com/HelpMom-Mobile-Grupo2/AppAndroid | [COMPLETAR: enlace de Firebase App Distribution] |
| App Acompañante (Flutter) | https://github.com/HelpMom-Mobile-Grupo2/AppFlutter | [COMPLETAR: enlace de Firebase App Distribution] |
