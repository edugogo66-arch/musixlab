# MusixLab · Documento maestro

**Revisión documental:** 1.3 · **Fecha de referencia:** 14 de diciembre de 2026  
**Ámbito:** dirección general del laboratorio. Este documento distingue acuerdos, estado confirmado por el usuario, propuestas y tareas pendientes.

## 1. Propósito y criterios pedagógicos

MusixLab es una familia de aplicaciones musicales interactivas para comprender visual e intuitivamente la música, conectar teoría y práctica instrumental y favorecer la exploración activa. Se priorizan el rigor teórico, la sencillez, la utilidad didáctica y la coherencia entre aplicaciones. Evitar elementos superfluos y la memorización desprovista de comprensión. Los informes de aprendizaje deben traducir los resultados en recomendaciones comprensibles y ejercicios concretos.

## 2. Identidad visual común

Estética cálida, elegante y minimalista. Iconos propios con identidad gráfica familiar. Paleta adoptada:

| Uso | Color | HEX |
|---|---|---|
| Fondo | Marfil | `#FAF7F0` |
| Arena | Beige cálido | `#C6B69C` |
| Superficies secundarias | Arena clara | `#E9E0D0` |
| Texto | Marrón oscuro | `#302820` |

### Código cromático de grados (norma adoptada)

| Grado | Color | HEX |
|---|---|---|
| I | Rojo | `#D94B4B` |
| II | Naranja | `#E99738` |
| III | Amarillo | `#E4CA45` |
| IV | Verde | `#56A568` |
| V | Azul | `#438BD1` |
| VI | Violeta | `#9364C9` |
| VII | Rosa | `#D36B9D` |

El color identifica el grado relativo, nunca la nota absoluta. Mantenerlo en cualquier tonalidad, modo, tabla o diagrama. Elementos no seleccionados: tonos neutros. El sistema de colores para especies interválicas aún no está definido; deberá distinguir grado tonal de intervalo respecto de una fundamental y conservar la coherencia del sistema existente. Propuesta: complementar los colores con etiquetas para no depender exclusivamente de la percepción cromática.

### Logotipos e iconos

Conservar los diseños existentes de MusixLab, Fifther y FretTrainer como referencias. Pendiente inventariar archivos originales, variantes, dimensiones, iconos instalables y rutas. Recibidos iconos de MusixLab, Fifther, FretTrainer, Flowline y ChordPath. Se conservan sin modificación.

## 3. Convenciones musicales

Nombres castellanos de las notas; cifrado americano para acordes; números romanos para grados; escritura enarmónica correcta según el contexto; distinción rigurosa entre número y especie de intervalo, tónica y fundamental. Mantener estas convenciones en textos, mapas, ejercicios y tablas.

## 4. Inventario de aplicaciones

| Aplicación | Versión confirmada | Estado al 14/12/2026 |
|---|---|---|
| MusixLab (portal) | 1.3 | Estable; publicado y verificado por Eduardo en Mac e iPhone |
| Fifther | 2.0 | Operativo; pruebas satisfactorias en Mac e iPhone |
| FretTrainer | No registrada | Operativo; mejoras de evaluación verificadas por el usuario |
| Flowline | 0.2.3 Beta | Publicada y probada satisfactoriamente según Eduardo |
| ChordPath | Sin versión | En diseño |
| Mapa interválico (nombre provisional) | Sin versión | Conceptualización; no implementado |

### 4.1. Portal MusixLab

Punto central de acceso a las aplicaciones. Conservar su identidad visual y su instalación como aplicación independiente. El usuario confirma su funcionamiento en Mac e iPhone. Cada incorporación futura deberá incluir acceso, icono, descripción y comprobación de enlaces y comportamiento móvil. La versión 1.3 incorpora cuatro tarjetas: Fifther, FretTrainer y Flowline con acceso, y ChordPath con icono y distintivo «En desarrollo», sin enlace. Dos columnas en Mac y una en móvil. El mapa interválico permanece en la hoja de ruta.

**Control de calidad (14/12/2026):** Eduardo confirma publicación, visualización en navegador del Mac, actualización de la aplicación del Dock sin reinstalación, funcionamiento en iPhone, acceso a las tres aplicaciones y última prueba en modo avión. Se declara estable la versión 1.3. Estas comprobaciones son comunicadas por el usuario, no una auditoría independiente del código ni de cada service worker.

**Mejoras estéticas opcionales:** integrar el fondo blanco del logotipo en la cabecera marfil, revisar tamaño del icono de ChordPath, contraste del de FretTrainer y altura de la cabecera. No bloquean la versión estable.

### 4.2. Fifther

**Consolidado:** círculo de quintas tridimensional, exploración de relaciones tonales y armónicas, biblioteca de 32 progresiones armónicas, presentación adaptada a Mac e iPhone. Versión 2.0 confirmada por el usuario.

**Pendiente (no implementado según el estado comunicado):** optimización visual; canciones de referencia; reproducción sonora; inversiones de acordes; conducción de voces; reharmonización. No atribuir estas funciones a la versión 2.0.

### 4.3. FretTrainer

**Consolidado:** aprendizaje de notas del diapasón, mapa del mástil, configuración de hasta 24 trastes, preguntas de entrenamiento, evaluación, informes personalizados, recomendaciones verbales y ejercicios de mejora. En el chat de desarrollo se corrigió un problema de evaluación que aparecía incluso sin respuestas incorrectas y se confirmó el funcionamiento de la sección de informes. El usuario confirmó también la aparición en el Dock.

**Pendiente de documentar:** versión exacta, inventario de archivos, cobertura de pruebas y configuración efectiva de instrumentos. No hay una nueva funcionalidad comprometida en la hoja de ruta actual.

### 4.4. Nueva aplicación: mapa interválico

Objetivo: mostrar la geometría de las relaciones interválicas en guitarra y bajo desde cualquier fundamental del diapasón. Funciones previstas: seleccionar una fundamental y una región del mástil; visualizar intervalos con código cromático permanente; explorar tríadas, acordes de cuatro notas y extensiones. Todo está pendiente de diseño o implementación.

Decisiones abiertas: nombre, icono, sistema cromático para especies interválicas, representación de equivalencias enarmónicas y extensiones, afinaciones y número de cuerdas admitidos, límites de región y controles de selección. No fijar estos detalles sin trabajarlos en el chat propio.

Complementariedad: FretTrainer responde a «¿qué nota estoy tocando?»; Fifther a «¿cómo se relaciona armónicamente?»; el mapa interválico a «¿dónde encuentro esa relación en el instrumento?».

### 4.5. Flowline

Laboratorio de continuidad melódica e improvisación, antes Conecta las notas. Lema: «La armonía cambia. La melodía fluye». Principio: «Destinos fijos, caminos variables». Versión 0.2.3 Beta publicada y probada según Eduardo; acceso desde el portal y prueba final en modo avión confirmados por Eduardo; instalación independiente y cobertura offline completa no documentadas. Destinos por grado y clase de nota, registro variable; ascenso hasta cuerda aguda y descenso dentro del sector; extensión de un traste a cada lado; enlace por movimiento conjunto; ritmo y repeticiones configurables. Ejemplo: B♭7 → Cmaj7. Se conserva la URL anterior.

### 4.6. ChordPath

Laboratorio visual de armonía y memorización de estándares de jazz. Nace del trabajo con Stella by Starlight. Integra memoria instrumental, visual y comprensión armónica. Previsto: itinerario de fundamentales en guitarra y bajo, nodos numerados y conectados, recorrido manual o animado, tempo configurable. No implementado. Icono recibido; tarjeta sin enlace de apertura aprobada.

## 5. Tecnología, GitHub y publicación

Acuerdos: aplicaciones PWA con HTML, CSS y JavaScript; publicación mediante GitHub Pages; adaptación a móviles, tabletas y ordenadores; instalación y funcionamiento sin conexión como objetivos comunes. Entregar paquetes completos, conservar funcionalidades previas, controlar versiones y caché y verificar funcionamiento.

### Registro de direcciones

| Aplicación | Repositorio GitHub | URL GitHub Pages |
|---|---|---|
| MusixLab | https://github.com/edugogo66-arch/musixlab | https://edugogo66-arch.github.io/musixlab/ |
| Fifther | https://github.com/edugogo66-arch/fifther | https://edugogo66-arch.github.io/fifther/ |
| FretTrainer | https://github.com/edugogo66-arch/frettrainer | https://edugogo66-arch.github.io/frettrainer/ |
| Flowline | https://github.com/edugogo66-arch/conecta-las-notas (por verificar) | https://edugogo66-arch.github.io/conecta-las-notas/ |
| ChordPath | No documentado | No publicada |
| Mapa interválico | No creado o no documentado | No publicada |

Direcciones de Fifther, FretTrainer y repositorio del portal recuperadas del HTML original. Portal publicado y comprobado por Eduardo; repositorio de Flowline inferido, pendiente de verificar. No se ha modificado GitHub desde esta sesión. Pendiente inventariar ramas y configuración de publicación.

## 6. Versionado, pruebas y mantenimiento

Mantener la numeración vigente. Propuesta pendiente de ratificación: versionado semántico MAYOR.MENOR.PARCHE (cambios incompatibles o sustanciales, ampliaciones compatibles y correcciones, respectivamente). No renumerar retrospectivamente las versiones actuales.

Procedimiento recomendado para cada entrega:

1. Registrar alcance, versión de partida y cambios previstos.
2. Conservar una copia o referencia de la última versión estable.
3. Preparar el paquete completo; revisar manifiesto, iconos, rutas y service worker cuando corresponda.
4. Actualizar identificadores de versión y caché cuando proceda; comprobar que la actualización no deja recursos obsoletos.
5. Probar funciones nuevas y anteriores, diseño adaptable, instalación y funcionamiento sin conexión; distinguir pruebas realizadas de las pendientes. Priorizar Mac e iPhone como dispositivos ya utilizados.
6. Publicar y verificar la URL real; actualizar el portal si procede.
7. Registrar versión, cambios, pruebas, incidencias y siguiente paso en este documento maestro.

No considerar una función implementada por el mero hecho de haberla diseñado. No considerar verificado un comportamiento que no se ha probado.

## 7. Organización y continuidad

Un chat por aplicación. Dirección general centraliza identidad, teoría, normas técnicas, portal, documentación, versiones y hoja de ruta. Chats existentes: Fifther, FretTrainer, Flowline y ChordPath. Este chat es «00 · MusixLab – Dirección general». Crear un chat específico para el mapa interválico cuando comience su desarrollo; numeración 01/02/03 propuesta, no requisito técnico.

Este archivo `MUSIXLAB.md` es la referencia de continuidad. Mantener una sola copia vigente en las fuentes del proyecto y una copia idéntica en la raíz del repositorio general; conservar el historial en GitHub. La revisión documental es independiente de la versión del portal. No es imprescindible dividirlo todavía. Si crece, separar `DESIGN.md`, `CHANGELOG.md` y `ROADMAP.md`; `README.md` para la presentación pública. Estas ubicaciones son propuestas, no archivos ya creados en GitHub.

Después de cada avance importante, actualizar la revisión documental, fecha, versiones, funciones comprobadas, tareas pendientes, decisiones y punto de recuperación. Incorporar las novedades procedentes de los chats particulares. En cada nueva sesión, utilizar la copia vigente del documento y contrastarla con el estado del código cuando sea necesario. La actualización requiere una intervención en una sesión o una edición explícita del archivo; no se realiza automáticamente entre chats. Al cerrar un avance importante, solicitar en el chat correspondiente un informe de cierre para dirección general y trasladarlo a este chat. Las instrucciones generales contienen principios permanentes; este documento contiene el estado cambiante.

## 8. Hoja de ruta general

| Línea | Prioridad propuesta | Resultado esperado | Estado |
|---|---|---|---|
| Publicar portal 1.3 y probar Mac/iPhone, caché y modo avión | Alta | Cuatro tarjetas y enlaces correctos | Completado; estable |
| ChordPath | Alta | Primer prototipo | En diseño |
| Flowline | Mantenimiento | Consolidar beta | Publicada |
| Inventario GitHub, URLs y versiones | Alta | Registro verificable de publicación | Pendiente |
| Inventario de iconos y logotipos | Alta | Referencias gráficas reutilizables | Pendiente |
| Consolidar documentación y mantenimiento del portal | Alta | Documento maestro accesible y enlaces comprobados | Rev. 1.3 preparada; sustitución en fuentes y GitHub pendiente |
| Definir mapa interválico | Alta | Especificación pedagógica, musical, visual y funcional | Conceptualización |
| Fifther: optimización visual | Por acordar | Mejor legibilidad y usabilidad | Pendiente |
| Fifther: canciones de referencia | Por acordar | Vincular progresiones con repertorio | Pendiente |
| Fifther: reproducción sonora | Por acordar | Escuchar relaciones y progresiones | Pendiente |
| Fifther: inversiones | Por acordar | Explorar disposiciones de acordes | Pendiente |
| Fifther: conducción de voces | Por acordar | Comprender enlaces entre acordes | Pendiente |
| Fifther: reharmonización | Por acordar | Explorar alternativas armónicas | Pendiente |
| FretTrainer | Mantenimiento | Preservar entrenamiento e informes | Operativo |

El orden de las seis mejoras de Fifther recoge la secuencia propuesta en dirección general, no un calendario vinculante. No existen fechas de entrega acordadas.

## 9. Registro de decisiones

| ID | Decisión | Estado |
|---|---|---|
| D001 | Dirección general centralizada | Adoptada |
| D002 | Chat propio por aplicación | Adoptada |
| D003 | Paleta cálida y minimalista común | Adoptada |
| D004 | Colores permanentes de los siete grados | Adoptada |
| D005 | PWA, HTML/CSS/JS, GitHub Pages | Adoptada |
| D006 | Conservar funcionalidades, entregar paquetes completos y controlar caché | Adoptada |
| D007 | Documento maestro actualizado tras avances importantes | Adoptada |
| D008 | Versionado semántico de tres componentes | Propuesta |
| D009 | Código cromático de especies interválicas | Pendiente |
| D010 | Inventario de repositorios, URLs e iconos | Pendiente |
| D011 | Documentación modular y ubicación en repositorio general | Propuesta |
| D013 | Portal 1.3: cuatro tarjetas, dos columnas en Mac y una en móvil; ChordPath sin enlace | Adoptada |
| D014 | Flowline conserva URL histórica | Adoptada |
| D015 | Portal 1.3 declarado estable tras pruebas del usuario | Adoptada |
| D016 | Una copia vigente del documento maestro en fuentes y otra idéntica en GitHub | Protocolo propuesto |
| D012 | Prioridades de la hoja de ruta y protocolo de entrega detallado | Propuesta |

## 10. Historial y punto de recuperación

**Rev. 1.0 · 25/11/2026:** consolidación del estado comunicado por el usuario y de los acuerdos disponibles de dirección general, Fifther y FretTrainer. Creación de este archivo Markdown, sin cambios en repositorios.

**Rev. 1.2 · 14/12/2026:** Flowline 0.2.3 publicada según usuario; ChordPath en diseño; iconos recibidos. Portal 1.3 preparado localmente sobre 1.2, sin publicación. Referencias SVG ausentes sustituidas por JPEG existentes. Caché actualizada.

**Rev. 1.3 · 14/12/2026:** portal 1.3 publicado y declarado estable tras las comprobaciones comunicadas por Eduardo. Se registran pruebas, mejoras estéticas no bloqueantes y protocolo de continuidad.

**Siguiente paso:** sustituir el documento maestro en fuentes del proyecto y GitHub; añadir el apartado de continuidad a las instrucciones generales si aún no se ha hecho. Retomar ChordPath en su chat específico para diseñar el primer prototipo. No es necesario modificar el código del portal.

**Ficha para futuras revisiones:** fecha y revisión documental; aplicación y versión; cambios confirmados; pruebas realizadas y pendientes; decisiones generales; errores abiertos; enlaces o referencia de entrega; siguiente paso.

---
**Principio rector:** cada elemento visual debe tener una razón musical y cada interacción una finalidad didáctica.


