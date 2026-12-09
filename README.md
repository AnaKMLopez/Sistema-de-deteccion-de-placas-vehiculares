
# Sistema de Detección y Gestión de Placas Vehiculares (Full-Stack)

![Android](https://img.shields.io/badge/Android-Kotlin%20%7C%20Jetpack%20Compose-3DDC84?style=flat&logo=android&logoColor=white)
![Python](https://img.shields.io/badge/Backend-Python%20%7C%20Flask%20%7C%20Gunicorn-3776AB?style=flat&logo=python&logoColor=white)
![YOLOv8](https://img.shields.io/badge/IA-YOLOv8%20%2B%20EasyOCR%20%2B%20PaddleOCR-FF6F00?style=flat)
![MySQL](https://img.shields.io/badge/Base%20de%20Datos-MySQL-4479A1?style=flat&logo=mysql&logoColor=white)

Sistema full-stack de visión artificial y movilidad diseñado para detectar matrículas vehiculares a partir de fotografías, asociarlas con sus propietarios en una base de datos y automatizar el reporte de incidencias con ubicación GPS en tiempo real (enfocado en proteger espacios reservados para personas con discapacidad).

---

## Demo

<div align="center">

[https://github.com/user-attachments/Video de Prueba de APP Movil.mp4](https://github.com/AnaKMLopez/Sistema-de-deteccion-de-placas-vehiculares/blob/main/Video%20de%20Prueba%20de%20APP%20Movil.mp4)

</div>

---

## Características principales

- **Detección e identificación híbrida por IA:** combina un modelo propio entrenado con **Ultralytics YOLOv8** para localizar la placa y un pipeline de OCR híbrido (**EasyOCR + PaddleOCR**) con validación manual en Python.
- **Aplicación móvil nativa (Android):** construida con **Kotlin**, **Jetpack Compose** y **Retrofit2**, con captura desde cámara y obtención automática de coordenadas GPS.
- **Registro y gestión de incidencias:** asociación de propietarios y vehículos en **MySQL** con historial acumulativo de reportes.
- **Notificaciones automáticas por correo:** envío de alertas vía **Gmail SMTP** al propietario cuando el vehículo alcanza el umbral de **3 o más incidencias**, incluyendo detalles y enlace de ubicación GPS.

---

## Arquitectura y diagrama de componentes

El proyecto implementa una arquitectura Cliente-Servidor de tres capas:

- **Cliente (`AndroidStudio/`):** UI, cámara, GPS y consumo HTTP multipart mediante `Retrofit2`.
- **Servidor y capa de IA (`Python/`):** API REST con **Flask** servida por **Gunicorn**, integración de **YOLOv8 + EasyOCR + PaddleOCR**, gestor SQL y servicio SMTP.
- **Capa de datos:** base de datos **MySQL** (`appPlacas`).

<div align="center">
  <img src="docs/images/Diagrama.png" alt="Diagrama de Componentes" width="500" />
</div>

---

## Estructura del proyecto

```text
.
├── README.md
├── docs/
│   └── images/
│       └── Diagrama.png                # Diagrama de componentes del sistema
├── AndroidStudio/
│   ├── app/
│   │   └── src/main/java/.../
│   │       ├── MainActivity.kt         # UI, cámara, GPS y RetrofitClient
│   │       └── api.kt                  # Definición de endpoints y modelos DTO
│   ├── gradle/
│   ├── build.gradle.kts
│   ├── settings.gradle.kts
│   ├── gradle.properties
│   └── gradlew
└── Python/
    ├── main.py                         # API REST en Flask (API Gateway)
    ├── detectorDePlacas.py             # Detección YOLOv8 + EasyOCR/PaddleOCR + filtros
    ├── operacionesSQL.py               # Consultas y transacciones con MySQL
    ├── enviarEmail.py                  # Servicio de notificaciones vía Gmail SMTP
    ├── best.pt                         # Modelo YOLOv8 (versión 1)
    ├── bestV2.pt                       # Modelo YOLOv8 final (versión en producción)
    ├── .env                            # Variables de entorno (NO subir a Git)
    └── Pruebas/                        # Scripts e imágenes de prueba
```

---

## Esquema de base de datos (MySQL)

Nombre de la base de datos: **`appPlacas`**

| Tabla | Propósito | Campos clave | Relaciones (FK) |
| :--- | :--- | :--- | :--- |
| `Personas` | Datos del propietario | `personaID` (PK), `nombre`, `apPaterno`, `apMaterno`, `email` (UNIQUE) | Ninguna |
| `Carros` | Información del vehículo | `carroID` (PK), `placa` (UNIQUE) | Ninguna |
| `Propietarios` | Relación Personas–Carros (N:M) | `personaID` (PK/FK), `carroID` (PK/FK) | `Personas.personaID`, `Carros.carroID` |
| `Incidencias` | Historial y contador de reportes | `personaID` (PK/FK), `carroID` (PK/FK), `numIncidencia` | `Personas.personaID`, `Carros.carroID` |

---

## API y comunicación Cliente–Servidor

### Endpoints principales (`POST`)

| Endpoint | Descripción | Flujo |
| :--- | :--- | :--- |
| `/enviarImagen` | Modo solo lectura: recibe una foto, detecta la placa y devuelve el texto sin guardar en BD | Cliente → Servidor (IA) → Cliente |
| `/registrarPlaca` | Registra un propietario y asocia su vehículo a partir de la placa detectada | Cliente → Servidor → MySQL |
| `/crearReporte` | Detecta la placa, guarda la incidencia con coordenadas GPS y envía correo si `numIncidencia >= 3` | Cliente (Imagen + GPS) → Servidor (IA + MySQL + SMTP) |

### Integración con Retrofit en Android

En `MainActivity.kt` se centraliza el cliente HTTP apuntando a la URL pública generada por `ngrok`:

```kotlin
object RetrofitClient {
    private const val BASE_URL = "[https://tu-url-gratuita.ngrok-free.dev](https://tu-url-gratuita.ngrok-free.dev)"
    val instance: ApiService by lazy {
        val retrofit = Retrofit.Builder()
            .baseUrl(BASE_URL)
            .addConverterFactory(GsonConverterFactory.create())
            .build()
        retrofit.create(ApiService::class.java)
    }
}
```

Los endpoints se declaran en `api.kt` respetando exactamente las rutas definidas en `Python/main.py`:

```kotlin
data class ApiResponse(
    @SerializedName("placa") val placa: String?,
    @SerializedName("mensaje") val mensaje: String?,
    @SerializedName("error") val error: String?,
    @SerializedName("nombre") val nombre: String?,
    @SerializedName("apPaterno") val apPaterno: String?,
    @SerializedName("email") val email: String?
)

interface ApiService {
    @Multipart
    @POST("enviarImagen")
    suspend fun subirParaDetectar(
        @Part imagen: MultipartBody.Part
    ): ApiResponse

    @Multipart
    @POST("registrarPlaca")
    suspend fun subirParaRegistrar(
        @Part imagen: MultipartBody.Part,
        @Part("nombre") nombre: RequestBody,
        @Part("apPaterno") apPaterno: RequestBody,
        @Part("apMaterno") apMaterno: RequestBody,
        @Part("email") email: RequestBody
    ): ApiResponse

    @Multipart
    @POST("crearReporte")
    suspend fun reportarIncidencia(
        @Part imagen: MultipartBody.Part,
        @Part("descripcion") descripcion: RequestBody,
        @Part("lat") lat: RequestBody,
        @Part("lng") lng: RequestBody
    ): ApiResponse
}
```

Ejemplo de consumo:

```kotlin
val apiResponse = RetrofitClient.instance.subirParaDetectar(body)
```

---

## Entrenamiento y evaluación del modelo (YOLOv8)

Se entrenó el modelo desde cero utilizando el [License Plate Detection Dataset (ANPR YOLO Format) de Kaggle](https://www.kaggle.com/datasets/harshitsingh09/license-plate-detection-dataset-anpr-yolo-format) en tres iteraciones:

| Iteración | Modelo base | Epochs | Duración aprox. | Observaciones |
| :--- | :--- | :---: | :---: | :--- |
| Default | `yolov8n.pt` | 25 | 1 hora | Prueba inicial |
| Normal | `yolov8n.pt` | 100 | 2 horas | Más ligero, pero con dificultad en algunas placas |
| Avanzado *(seleccionado)* | `yolov8s.pt` | 150 | 6 horas | Mayor precisión y robustez (`bestV2.pt`) |

Comandos utilizados:

```bash
# Modelo nano (100 epochs)
yolo task=detect mode=train model=yolov8n.pt data=ruta/data.yaml epochs=100 imgsz=640

# Modelo small (150 epochs - seleccionado)
yolo task=detect mode=train model=yolov8s.pt data=ruta/data.yaml epochs=150 imgsz=640
```

![Resultado final de entrenamiento en terminal](https://media.discordapp.net/attachments/397544726531801100/1444767491862691961/a9bd1c13-d521-450c-97b9-5cb7689baeec.png?ex=692de814&is=692c9694&hm=ac4a0ba6b389b92dca2630bee473b91c8feae8aa726bbe5a9b70b4100fb0cf5c&=&format=webp&quality=lossless)

### Métricas y ajuste de umbral de confianza

![Matriz de Confusión](https://media.discordapp.net/attachments/397544726531801100/1444777304877301911/confusion_matrix.png?ex=692df138&is=692c9fb8&hm=bc759b86c07602e2c7ed8da8772a6a3f5ca14b9b2049b1d2f3d5d78a13918a3f&=&format=webp&quality=lossless&width=1313&height=985)

Sobre el conjunto de evaluación de **158 placas**, el modelo detectó **136 correctamente**, con **9 falsos positivos** y **22 falsos negativos** (~13.92% de margen de error).

![Curva F1 Score](https://media.discordapp.net/attachments/397544726531801100/1444779015457210399/BoxF1_curve.png?ex=692df2cf&is=692ca14f&hm=2def858558e02e21dc81de87da9fa621e6d443c4ee4f5e6bf450c2ac1c7d716b&=&format=webp&quality=lossless&width=1322&height=881)

Aunque la curva F1 señala un óptimo teórico cercano a **`0.514`**, en pruebas reales con fotografías de teléfono el modelo descartaba placas con ángulos o iluminación distintos al dataset. Para resolverlo sin re-etiquetar un dataset completo, se redujo el umbral de confianza a **`0.15`** y se delegó el descarte de falsos positivos a funciones de validación y filtrado en `detectorDePlacas.py`.

---

## Instalación y ejecución

### Requisitos previos

- **MySQL** (XAMPP, MySQL Server o MariaDB) con la base de datos `appPlacas`.
- **Python 3.x** con `pip`.
- **Android Studio** y un dispositivo físico Android.
- **ngrok** instalado y autenticado.

### 1. Configurar el Backend (`Python/`)

```bash
cd Python
python -m venv .venv

# Linux / macOS
source .venv/bin/activate
# Windows
.\.venv\Scripts\activate

pip install flask gunicorn ultralytics easyocr paddlepaddle paddleocr Pillow opencv-python-headless mysql-connector-python python-dotenv numpy
```

Verifica que `bestV2.pt` esté en la raíz de `Python/` y crea el archivo `Python/.env` con tus credenciales:

```env
DB_PASSWORD="tu_password_de_mysql"
EMAIL_PASSWORD="xxxx xxxx xxxx xxxx"
```

> Usa una **Contraseña de aplicación de Google** para `EMAIL_PASSWORD`, no tu contraseña habitual de Gmail.

### 2. Iniciar los servicios (3 terminales)

1. **Base de datos:** inicia el servicio de MySQL (por ejemplo, desde XAMPP).
2. **Servidor backend (Gunicorn):**
   ```bash
   cd Python
   source .venv/bin/activate
   gunicorn -w 4 -b 0.0.0.0:5000 main:app
   ```
3. **Túnel público (ngrok):**
   ```bash
   ngrok http 5000
   ```
   Copia la URL HTTPS generada (ej. `https://xxxx.ngrok-free.dev`).

### 3. Configurar y ejecutar Android (`AndroidStudio/`)

1. Abre la carpeta `AndroidStudio/` en Android Studio.
2. En `MainActivity.kt`, actualiza `BASE_URL` dentro de `RetrofitClient` con la URL HTTPS actual de `ngrok` (debe actualizarse cada vez que se reinicie el túnel gratuito).
3. Compila y ejecuta en un dispositivo Android físico.

---

## Solución de problemas (Troubleshooting)

| Problema | Causa probable | Solución |
| :--- | :--- | :--- |
| Error de conexión al servidor | Gunicorn está detenido o expiró la URL de `ngrok` | Verifica que el backend esté activo y actualiza `BASE_URL` en `MainActivity.kt` |
| Placa no detectada o mal leída | Imagen borrosa, poca luz, ángulo muy cerrado u obstrucción | Toma la foto con buena iluminación, lo más frontal posible (en modo horizontal si es necesario) |
| No llegan los correos de alerta | `EMAIL_PASSWORD` mal configurado en `.env` | Genera y coloca una App Password válida de Google en `Python/.env` |
| La app no instala/ejecuta | Incompatibilidad con versiones antiguas de Android | Revisa el `minSdk` / `targetSdk` en los archivos `build.gradle.kts` |

---

## Autores

- **Edgar Borbón Sánchez**
- **Ana Karen Millán López**

Proyecto académico desarrollado para *Tópicos de Inteligencia Artificial* — Instituto Tecnológico de Culiacán.

