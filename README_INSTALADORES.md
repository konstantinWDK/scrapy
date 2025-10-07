# 📦 Instaladores Google My Business Scraper

Este documento explica cómo crear ejecutables independientes de tu aplicación para Windows y Linux.

## 🎯 Objetivo

Crear ejecutables que permitan a los usuarios instalar y usar la aplicación **sin necesidad de instalar Python ni dependencias**.

## 📂 Estructura de Carpetas

```
Documentos/scrapy/
├── scraper-google-my-business/           # Código fuente original
│   ├── scraper_gui.py
│   ├── requirements.txt
│   └── ...
├── scraper-google-my-business-windows/   # Compilador para Windows
│   ├── build_windows.bat
│   ├── scraper.spec
│   ├── README.md
│   └── dist/                             # (generado después de compilar)
│       └── GoogleMyBusinessScraper.exe
└── scraper-google-my-business-linux/     # Compilador para Linux
    ├── build_linux.sh
    ├── scraper.spec
    ├── README.md
    └── dist/                             # (generado después de compilar)
        └── GoogleMyBusinessScraper
```

## 🚀 Pasos para Crear los Instaladores

### Para Windows

1. **En un PC con Windows:**
   ```cmd
   cd Documentos\scrapy\scraper-google-my-business-windows
   build_windows.bat
   ```

2. **Espera a que termine** (puede tardar 3-5 minutos la primera vez)

3. **El ejecutable estará en:** `dist/GoogleMyBusinessScraper.exe`

4. **Distribuir:** Copia el archivo `.exe` a cualquier PC Windows y úsalo sin instalación

### Para Linux

1. **En un PC con Linux:**
   ```bash
   cd ~/Documentos/scrapy/scraper-google-my-business-linux
   ./build_linux.sh
   ```

2. **Espera a que termine** (puede tardar 3-5 minutos la primera vez)

3. **El ejecutable estará en:** `dist/GoogleMyBusinessScraper`

4. **Distribuir:**
   ```bash
   # Dale permisos de ejecución
   chmod +x dist/GoogleMyBusinessScraper

   # Copia el archivo a otro PC Linux y ejecútalo
   ./GoogleMyBusinessScraper
   ```

## ✨ Nueva Funcionalidad: Configuración de API desde la Interfaz

La aplicación ahora incluye una pestaña de **"Configuración"** donde los usuarios pueden:

- ✅ Ingresar su API Key directamente desde la interfaz
- ✅ Guardar la API Key de forma segura
- ✅ Cargar API Key desde un archivo
- ✅ Ver el estado de la configuración de la API
- ✅ Mostrar/Ocultar la API Key para mayor seguridad

### Cómo usar la nueva función:

1. Abre la aplicación
2. Ve a la pestaña **"Configuración"**
3. Ingresa tu Google Places API Key
4. Haz clic en **"Guardar API Key"**
5. Listo! Ya puedes usar la aplicación

## 🔑 Formas de Configurar la API Key

Los usuarios tienen **3 opciones** para configurar su API Key:

### 1. Desde la Interfaz (🔥 Recomendado - NUEVO)
- Abre la aplicación
- Pestaña "Configuración"
- Ingresa y guarda la API Key

### 2. Archivo de texto
- Crea `google_api_key.txt` junto al ejecutable
- Pega tu API Key dentro

### 3. Variable de entorno
- **Windows:** Variable `GOOGLE_PLACES_API_KEY`
- **Linux:** `export GOOGLE_PLACES_API_KEY="tu_key"`

## 📋 Requisitos para Compilar

### Windows
- Windows 7 o superior
- Python 3.7+
- Conexión a internet

### Linux
- Cualquier distribución moderna
- Python 3.7+
- Conexión a internet
- Entorno gráfico (para probar la aplicación)

## ⚙️ Cómo Funciona PyInstaller

PyInstaller empaqueta:
- ✅ El intérprete de Python
- ✅ Todas las librerías necesarias (requests, tkinter, BeautifulSoup, etc.)
- ✅ Tu código
- ✅ Todo en un solo ejecutable

**Ventajas:**
- Los usuarios no necesitan instalar nada
- Un solo archivo ejecutable
- Fácil de distribuir

**Desventajas:**
- El ejecutable es grande (40-80 MB)
- Debe compilarse en cada plataforma (Windows en Windows, Linux en Linux)

## 🔧 Personalización

### Cambiar el nombre del ejecutable

Edita el archivo `.spec` en cada carpeta:

```python
exe = EXE(
    # ...
    name='TuNombreAqui',  # Cambia esto
    # ...
)
```

### Agregar un icono (Windows)

1. Coloca un archivo `.ico` en la carpeta de Windows
2. Edita `scraper.spec`:
   ```python
   exe = EXE(
       # ...
       icon='mi_icono.ico',  # Agrega esto
   )
   ```

### Reducir tamaño del ejecutable

En el archivo `.spec`, cambia:
```python
exe = EXE(
    # ...
    upx=True,  # Comprime el ejecutable
    # ...
)
```

## 📊 Comparación de Métodos de Distribución

| Método | Ventajas | Desventajas |
|--------|----------|-------------|
| **Ejecutable (PyInstaller)** | ✅ No requiere instalación<br>✅ Fácil para usuarios finales | ❌ Archivo grande<br>❌ Debe compilarse por plataforma |
| **Script Python** | ✅ Archivo pequeño<br>✅ Fácil de modificar | ❌ Requiere Python instalado<br>❌ Requiere instalar dependencias |
| **Docker** | ✅ Entorno aislado<br>✅ Consistente | ❌ Requiere Docker<br>❌ Complejo para usuarios no técnicos |

## 🐛 Solución de Problemas

### Error: "No se encuentra python"
- Asegúrate de tener Python 3.7+ instalado
- Verifica que esté en el PATH del sistema

### Error: "PyInstaller failed to execute"
- Reinstala PyInstaller: `pip install --upgrade pyinstaller`
- Verifica que no haya antivirus bloqueando

### El ejecutable no funciona en otro PC
- **Windows:** Compílalo en la versión de Windows más antigua que desees soportar
- **Linux:** Compílalo en la distribución más antigua o usa Docker para compatibilidad

### Ejecutable detectado como virus
- Es un falso positivo común con PyInstaller
- Agrega el ejecutable a las excepciones del antivirus
- Puedes firmar digitalmente el ejecutable para mayor confianza

## 📚 Recursos Adicionales

- [PyInstaller Documentation](https://pyinstaller.org/)
- [Python Packaging Guide](https://packaging.python.org/)
- [Google Places API](https://developers.google.com/maps/documentation/places/web-service)

## 👨‍💻 Créditos

- **Desarrollador:** Konstantin Koshkarev
- **Web:** [webdesignerk.com](https://webdesignerk.com)
- **Herramienta de compilación:** PyInstaller

---

**¿Preguntas?** Consulta los README individuales en cada carpeta de compilación para más detalles específicos de cada plataforma.
