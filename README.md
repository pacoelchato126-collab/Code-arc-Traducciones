# Extensión Tachiyomi/Mihon — Code Arc Traducciones

Extensión para leer los mangas de **codearctraducciones.com** en la app Tachiyomi o Mihon (Android).

---

## 📁 Estructura del proyecto

```
CodeArcTraducciones/
├── build.gradle
├── src/
│   └── main/
│       ├── AndroidManifest.xml
│       └── kotlin/
│           └── eu/kanade/tachiyomi/extension/es/codearctraducciones/
│               └── CodeArcTraducciones.kt
└── README.md
```

---

## 🛠️ Cómo compilar e instalar

### Paso 1 — Clonar el repositorio base de Keiyoushi

```bash
git clone https://github.com/keiyoushi/extensions-source.git
cd extensions-source
```

### Paso 2 — Copiar esta extensión al proyecto

Copia la carpeta `CodeArcTraducciones/` dentro de:

```
extensions-source/src/es/CodeArcTraducciones/
```

La ruta final debe quedar así:
```
extensions-source/src/es/CodeArcTraducciones/build.gradle
extensions-source/src/es/CodeArcTraducciones/src/main/...
```

### Paso 3 — Abrir en Android Studio

1. Abre Android Studio.
2. Selecciona **File → Open** y abre la carpeta `extensions-source`.
3. Espera a que Gradle sincronice el proyecto.

### Paso 4 — Compilar el APK

En la terminal de Android Studio (o en tu terminal con el proyecto abierto):

```bash
./gradlew :src:es:CodeArcTraducciones:assembleDebug
```

El APK generado estará en:
```
src/es/CodeArcTraducciones/build/outputs/apk/debug/
```

### Paso 5 — Instalar en tu celular

1. Activa **"Fuentes desconocidas"** en Ajustes → Seguridad de tu Android.
2. Copia el APK a tu celular (por cable, Bluetooth o Google Drive).
3. Ábrelo y acepta la instalación.
4. Abre Tachiyomi/Mihon → **Extensiones** → la extensión **Code Arc Traducciones** debería aparecer ya instalada.

---

## 🔍 Cómo funciona el scraper

| Función | URL usada |
|---|---|
| Lista popular | `https://codearctraducciones.com/mangas/ranking` |
| Últimas actualizaciones | `https://codearctraducciones.com/mangas/list` |
| Búsqueda | `https://codearctraducciones.com/mangas/list?search=QUERY` |
| Detalle del manga | `https://codearctraducciones.com/mangas/{slug}` |
| Lista de capítulos | Extraída del detalle del manga |
| Lector de capítulo | `https://codearctraducciones.com/mangas/reader/{slug}/{num}/cascade` |
| Portadas | `https://codearctraducciones.com/uploads/manga/{slug}/portada.webp` |

---

## ⚠️ Notas importantes

- Esta extensión está marcada como **NSFW** (`isNsfw = true`) por el contenido adulto del sitio.
- Algunos capítulos pueden ser exclusivos de Patreon y no cargará sus imágenes sin sesión activa.
- El sitio usa Next.js, por lo que algunas páginas cargan contenido dinámicamente. Si el lector de capítulos falla, puede ser necesario agregar soporte de JavaScript usando `WebViewFetchInterceptor`.
- Si el sitio cambia su estructura HTML, puede ser necesario actualizar los selectores CSS en `CodeArcTraducciones.kt`.

---

## 🔧 Solución de problemas comunes

**El lector no carga imágenes:**
El sitio puede proteger las imágenes con headers de referencia. Agrega este header en la clase:

```kotlin
override fun headersBuilder() = super.headersBuilder()
    .add("Referer", baseUrl)
    .add("Origin", baseUrl)
```

**Los capítulos no aparecen:**
Verifica que el selector `a[href*='/mangas/reader/']` siga siendo válido abriendo el HTML de una página de manga en el navegador.

---

## 📦 Requisitos

- Android Studio (versión reciente)
- JDK 17+
- Android SDK con API 29+
- Tachiyomi o Mihon instalado en el celular
