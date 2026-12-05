# 🛠️ Preparación del proyecto para trabajar con Room

## Crear un nuevo proyecto

1. **Selecciona** la opción de actividad vacía (**Empty Activity**) con Jetpack Compose.
2. **Asigna un nombre al proyecto**, por ejemplo: Lista de Deseos.
3. Comprueba que el namespace coincide con el indicado para la práctica, por ejemplo es.uva.inf5g.psm.listadedeseos.
4. Ejecuta el proyecto recién creado para comprobar que compila antes de añadir nada.

## Configurar las dependencias de Room

> No actualices Kotlin ni vuelvas a configurar Compose, Navigation o Core KTX si el proyecto creado ya los incorpora. En esta práctica solo añadiremos lo necesario para Room.

Usaremos Room 2 y KSP. Las versiones deben ser compatibles con las versiones de Kotlin y Android Gradle Plugin del proyecto. Si se proporciona una plantilla del curso, conserva sus versiones y no las actualices por separado.

### 1. Añadir la versión y las bibliotecas al catálogo

Abre gradle/libs.versions.toml. Añade estas líneas dentro de las secciones [versions] y [libraries] que ya existen. No copies otra vez los encabezados de sección si ya están en el archivo. Para el proyecto de este ejemplo, con Kotlin 2.2.10 y AGP 9.4.1, usa Room 2.8.5:

    [versions]
    room = "2.8.5"

    [libraries]
    androidx-room-runtime = { module = "androidx.room:room-runtime", version.ref = "room" }
    androidx-room-ktx = { module = "androidx.room:room-ktx", version.ref = "room" }
    androidx-room-compiler = { module = "androidx.room:room-compiler", version.ref = "room" }

Sincroniza Gradle. Si ya hay alias equivalentes, no los dupliques.

### 2. Añadir KSP

KSP debe ser compatible con Kotlin y con Gradle. Para este proyecto, Kotlin es 2.2.10 y AGP es 9.4.1; usa KSP 2.3.15. Añade las líneas dentro de las secciones [versions] y [plugins] ya existentes. No copies los marcadores entre ángulos de versiones anteriores: no son números de versión válidos.

    [versions]
    ksp = "2.3.15"

    [plugins]
    ksp = { id = "com.google.devtools.ksp", version.ref = "ksp" }

Sincroniza Gradle. Si la plantilla ya declara KSP, conserva la configuración existente.

### 3. Aplicar KSP y las dependencias de Room en el módulo app

En build.gradle.kts del módulo app, aplica el plugin usando el alias del catálogo:

    plugins {
        // Conserva los plugins que ya tiene el proyecto
        alias(libs.plugins.ksp)
    }

En dependencies, añade:

    dependencies {
        implementation(libs.androidx.room.runtime)
        implementation(libs.androidx.room.ktx)
        ksp(libs.androidx.room.compiler)
    }

El compilador de Room va en ksp(...); no se añade como implementation(...). No excluyas com.intellij:annotations de forma preventiva. Si aparece un error de clases duplicadas, revisa el árbol de dependencias y las versiones realmente resueltas antes de modificar exclusiones.

Sincroniza Gradle y compila el proyecto. Si hay un error, guarda el texto completo para revisarlo en clase. No se espera que Room produzca un error al añadirse correctamente.

## Dependencias que no hay que volver a añadir

- **Kotlin:** no cambies su versión para empezar a usar Room.
- **Compose Compiler:** los proyectos Compose actuales creados con Android Studio ya llevan la configuración correspondiente. No añadas un segundo alias/plugin sin que la plantilla del curso lo requiera.
- **Navigation Compose, Core KTX y bibliotecas de Compose:** consérvalas si ya las usa el proyecto. No se añaden como parte de la configuración de Room.
- **KSP:** sí es necesario para procesar las anotaciones de Room en Kotlin; el plugin se aplica al módulo y el compilador de Room se declara con ksp(...).

Con esto queda preparado el proyecto. En la siguiente clase crearemos la entidad, el DAO y la base de datos, y conectaremos Room con la aplicación.

