# 📦 Instaladores - Google My Business Scraper v1.1.0

Este repositorio contiene dos instaladores portátiles para **Windows** y **Linux**.

## 🆕 Novedades en v1.1.0

- 🔐 **Guardado seguro de API Key**: Cifrado AES-256 para mayor seguridad
- 💾 **Persistencia automática**: La API Key se carga automáticamente al iniciar
- 🖥️ **Interfaz mejorada**: Nueva pestaña de configuración con gestión visual
- 🔄 **Compatibilidad total**: Funciona con archivos de configuración antiguos

## 🚀 Descarga Rápida

### Para Windows 🪟
📁 **Carpeta:** [scraper-google-my-business-windows/compilado/](scraper-google-my-business-windows/compilado/)

1. Descarga `GoogleMyBusinessScraper.exe`
2. Ejecuta el archivo (doble clic)
3. [Ver instrucciones completas](scraper-google-my-business-windows/compilado/INSTRUCCIONES_INSTALACION.md)

### Para Linux 🐧
📁 **Carpeta:** [scraper-google-my-business-linux/compilado/](scraper-google-my-business-linux/compilado/)

1. Descarga `GoogleMyBusinessScraper`
2. Dale permisos: `chmod +x GoogleMyBusinessScraper`
3. Ejecuta: `./GoogleMyBusinessScraper`
4. [Ver instrucciones completas](scraper-google-my-business-linux/compilado/INSTRUCCIONES_INSTALACION.md)

## ✨ Características

- ✅ **No requiere Python** ni instalación de dependencias
- ✅ **Portátil** - un solo archivo ejecutable
- ✅ **Configuración visual** de API Key desde la interfaz
- ✅ **Scraping de Google My Business** con control de velocidad
- ✅ **Exportación** a JSON y CSV
- ✅ **Extracción de emails** desde sitios web (experimental)
- ✅ **Gestión de archivos** integrada

## 📖 Documentación

- [Instrucciones de instalación Windows](scraper-google-my-business-windows/compilado/INSTRUCCIONES_INSTALACION.md)
- [Instrucciones de instalación Linux](scraper-google-my-business-linux/compilado/INSTRUCCIONES_INSTALACION.md)
- [Código fuente](scraper-google-my-business/)

## 🔑 Configuración Inicial

### 1. Obtén tu API Key de Google Places

1. Ve a [Google Cloud Console](https://console.cloud.google.com/)
2. Crea un proyecto nuevo
3. Habilita **"Places API"**
4. Ve a **"Credenciales"** y crea una API Key
5. Copia la API Key generada

### 2. Configura la API Key en la Aplicación

Al abrir la aplicación:
1. Ve a la pestaña **"Configuración"**
2. Pega tu API Key
3. Haz clic en **"Guardar API Key"**

¡Listo! Ya puedes usar la aplicación.

## 🎯 Uso Básico

1. **Pestaña "Scraper"**
   - Ingresa una búsqueda (ej: "restaurantes en Madrid")
   - Selecciona los campos que quieres extraer
   - Ajusta la velocidad de scraping si lo deseas
   - Haz clic en "Iniciar Scraping"

2. **Pestaña "Gestión de Archivos"**
   - Ver archivos generados
   - Exportar resultados
   - Eliminar archivos antiguos

3. **Pestaña "Configuración"**
   - Actualizar API Key
   - Ver estado de configuración

## 💾 Archivos Generados

La aplicación crea automáticamente:
- `data/` - Carpeta con resultados del scraping
- `google_api_key.txt` - Tu API Key (cifrada localmente)

## 🖥️ Compatibilidad

### Windows
- ✅ Windows 7 SP1 o superior
- ✅ Windows 10/11 (recomendado)
- ✅ 64 bits

### Linux
- ✅ Ubuntu 18.04+
- ✅ Debian 10+
- ✅ Fedora 30+
- ✅ Linux Mint 19+
- ✅ Arch Linux
- ✅ x86_64 (64 bits)

## 🔧 Compilar Tú Mismo

Si prefieres compilar la aplicación desde el código fuente:

### Linux
```bash
cd scraper-google-my-business-linux
./build_linux.sh
```

### Windows
```cmd
cd scraper-google-my-business-windows
build_windows.bat
```

Los ejecutables se generarán en `dist/` y se copiarán automáticamente a `compilado/`

## 🐛 Problemas Comunes

### Windows: Antivirus bloquea el ejecutable
Es un falso positivo común con PyInstaller. Solución:
- Agrega el .exe a las excepciones del antivirus
- O descarga y compila tú mismo el código fuente

### Linux: Permission denied
```bash
chmod +x GoogleMyBusinessScraper
```

### Ambos: Error de API Key
Verifica que:
1. Tu API Key sea válida
2. Tengas "Places API" habilitada en Google Cloud
3. No hayas excedido el límite de peticiones

## 📊 Estructura del Repositorio

```
scrapy/
├── scraper-google-my-business/              # Código fuente
│   ├── scraper_gui.py                       # Aplicación principal
│   ├── requirements.txt                     # Dependencias Python
│   └── README.md                            # Documentación del código
│
├── scraper-google-my-business-windows/      # Instalador Windows
│   ├── compilado/                           # 📥 DESCARGA AQUÍ
│   │   ├── GoogleMyBusinessScraper.exe      # Ejecutable Windows
│   │   └── INSTRUCCIONES_INSTALACION.md    # Guía de instalación
│   ├── build_windows.bat                    # Script de compilación
│   └── scraper.spec                         # Config PyInstaller
│
└── scraper-google-my-business-linux/        # Instalador Linux
    ├── compilado/                           # 📥 DESCARGA AQUÍ
    │   ├── GoogleMyBusinessScraper          # Ejecutable Linux
    │   └── INSTRUCCIONES_INSTALACION.md    # Guía de instalación
    ├── build_linux.sh                       # Script de compilación
    └── scraper.spec                         # Config PyInstaller
```

## 🔒 Seguridad y Privacidad

- ✅ Tu API Key se almacena **solo en tu PC**
- ✅ No se envían datos a terceros
- ✅ Código fuente abierto y auditable
- ✅ Sin telemetría ni rastreo

## 📄 Licencia

Este proyecto es de código abierto. Consulta el archivo LICENSE para más detalles.

## 👨‍💻 Créditos

**Desarrollador:** Konstantin Koshkarev
**Web:** [webdesignerk.com](https://webdesignerk.com)

## 🤝 Contribuir

¿Encontraste un bug o quieres agregar una función?

1. Fork este repositorio
2. Crea una rama: `git checkout -b nueva-funcion`
3. Haz commit: `git commit -am 'Agregar nueva función'`
4. Push: `git push origin nueva-funcion`
5. Crea un Pull Request

## 📞 Soporte

Si tienes problemas:
1. Revisa las [instrucciones de instalación](#-descarga-rápida)
2. Consulta [problemas comunes](#-problemas-comunes)
3. Abre un issue en GitHub

---

**¡Disfruta scrapeando!** 🚀
