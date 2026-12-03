# Tarea 6 · App con Firebase y Compose (Make It So)

**Curso:** Kotlin / Android
**Alumno:** AlexLM03
**App:** Make It So (`com.google.firebase.example.makeitso`)
**Codelab:** [Build an Android app with Firebase and Compose](https://firebase.google.com/codelabs/build-android-app-with-firebase-compose?hl=es-419)

## ¿Qué hace la app?

Es una lista de tareas ("todo list") con autenticación:

- **Registro e inicio de sesión** con correo y contraseña.
- Cada usuario ve **sus propias listas** de tareas.
- Crear, editar y borrar **listas** y **tareas**, con prioridad y fecha límite.
- Los datos se guardan en **Cloud Firestore** y se sincronizan en tiempo real.
- **Crashlytics** registra errores de la app y **Analytics** los eventos de uso.

## ¿Qué se practicó?

- **Firebase Authentication** (correo/contraseña) con validación de formularios.
- **Cloud Firestore**: colecciones, documentos, consultas y listeners en tiempo real.
- Modelos de datos (`TodoList`, `TodoItem`, `User`, `Priority`) y mapeo desde/hacia Firestore.
- **Hilt** para inyección de dependencias (`@HiltAndroidApp`, `@Inject`, módulos).
- **KSP** para generación de código (Hilt y Room-like processors).
- **Navigation Compose** con rutas y paso de argumentos.
- **ViewModel + StateFlow** para el estado de cada pantalla.
- UI con **Material 3**: `Scaffold`, `TopAppBar`, `Card`, `TextField`, `DatePicker`.
- Manejo de errores centralizado (`ErrorMessage`) y pantallas de carga.
- Configuración del proyecto con `google-services.json` y el plugin de Google Services.

## Requisito importante: `google-services.json`

El repositorio incluye un `app/google-services.json` **de ejemplo** para que el proyecto compile
sin tus credenciales. Para que la app funcione de verdad:

1. Crea un proyecto en [Firebase Console](https://console.firebase.google.com/).
2. Registra la app Android con el paquete `com.google.firebase.example.makeitso`.
3. Descarga tu `google-services.json` y reemplaza `app/google-services.json`.
4. En Firebase habilita **Authentication > Email/Password** y crea una base **Firestore**.

## Cómo ejecutar

1. Abre la carpeta en **Android Studio**.
2. Reemplaza `app/google-services.json` por el de tu proyecto (opcional para compilar).
3. Ejecuta el módulo `app` en un emulador o dispositivo (API 23+).

Por consola:

```bash
./gradlew assembleDebug
```

> Nota: si usas el JSON de ejemplo, la app abre pero el login y Firestore fallarán porque el
> proyecto no existe. Es el comportamiento esperado.

## Estructura principal

```
app/src/main/java/com/google/firebase/example/makeitso/
├── data/
│   ├── datasource/      # Acceso remoto a Auth y Firestore
│   ├── injection/       # Módulos de Hilt
│   ├── model/           # TodoList, TodoItem, User, Priority
│   └── repository/      # AuthRepository, TodoListRepository, TodoItemRepository
├── ui/
│   ├── signin/ signup/  # Autenticación
│   ├── home/            # Listas del usuario
│   ├── todolist/        # Tareas de una lista
│   ├── todoitem/        # Detalle/edición de tarea
│   ├── settings/        # Preferencias y cierre de sesión
│   └── shared/          # Componentes reutilizables
├── MainActivity.kt
└── MainViewModel.kt
```

## Idea clave para la exposición

Firebase aporta el **backend completo** (auth + base de datos + monitoreo). La app solo define
repositorios y ViewModels; Hilt se encarga de entregar las dependencias y Compose de dibujar el
estado.
