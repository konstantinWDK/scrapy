# 🚀 Guía Rápida - Google My Business Scraper

## ✨ Novedades

### Nueva funcionalidad añadida:
- ✅ **Configuración de API desde la interfaz**: Ahora puedes configurar tu API Key directamente desde la aplicación sin editar archivos
- ✅ **Compiladores listos**: Crea ejecutables para Windows y Linux sin dependencias

---

## 📦 Para Compilar Ejecutables

### Windows
```cmd
cd scraper-google-my-business-windows
build_windows.bat
```
**Resultado:** `dist/GoogleMyBusinessScraper.exe`

### Linux
```bash
cd scraper-google-my-business-linux
./build_linux.sh
```
**Resultado:** `dist/GoogleMyBusinessScraper`

---

## 🔑 Para Configurar la API Key

### Método 1: Desde la Interfaz (RECOMENDADO - NUEVO ✨)
1. Abre la aplicación
2. Pestaña **"Configuración"**
3. Ingresa tu API Key
4. Clic en **"Guardar API Key"**

### Método 2: Archivo de texto
```bash
echo "TU_API_KEY" > google_api_key.txt
```

### Método 3: Variable de entorno
```bash
# Linux/Mac
export GOOGLE_PLACES_API_KEY="TU_API_KEY"

# Windows
set GOOGLE_PLACES_API_KEY=TU_API_KEY
```

---

## 🎯 Para Usar la Aplicación

### Modo Desarrollo (requiere Python)
```bash
cd scraper-google-my-business
python3 scraper_gui.py
```

### Modo Ejecutable (sin Python)
- **Windows:** Doble clic en `GoogleMyBusinessScraper.exe`
- **Linux:** `./GoogleMyBusinessScraper`

---

## 📂 Estructura del Proyecto

```
scrapy/
├── scraper-google-my-business/           ← Código fuente
├── scraper-google-my-business-windows/   ← Compilador Windows
├── scraper-google-my-business-linux/     ← Compilador Linux
├── README_INSTALADORES.md                ← Documentación completa
└── GUIA_RAPIDA.md                        ← Este archivo
```

---

## 🔧 Cambios Realizados

### En `scraper_gui.py`:
1. ✅ Nueva pestaña "Configuración" con interfaz gráfica
2. ✅ Funciones para guardar/cargar/limpiar API Key
3. ✅ Validación de API Key con feedback visual
4. ✅ Opción para mostrar/ocultar la API Key
5. ✅ Indicador de estado de configuración

### Archivos Nuevos Creados:
- `scraper-google-my-business-windows/`
  - `build_windows.bat` - Script de compilación
  - `scraper.spec` - Configuración de PyInstaller
  - `README.md` - Instrucciones detalladas
  - `.gitignore` - Ignora archivos generados

- `scraper-google-my-business-linux/`
  - `build_linux.sh` - Script de compilación
  - `scraper.spec` - Configuración de PyInstaller
  - `README.md` - Instrucciones detalladas
  - `.gitignore` - Ignora archivos generados

- `README_INSTALADORES.md` - Documentación completa
- `GUIA_RAPIDA.md` - Esta guía

---

## 💡 Ventajas del Sistema de Instaladores

### Para Desarrolladores:
- ✅ Un solo comando para compilar
- ✅ Configuración automática incluida
- ✅ Scripts de compilación reutilizables

### Para Usuarios Finales:
- ✅ No necesitan instalar Python
- ✅ No necesitan instalar librerías
- ✅ Un solo archivo ejecutable
- ✅ Configuración de API desde la interfaz

---

## 📝 Próximos Pasos

1. **Probar la nueva función de configuración:**
   ```bash
   cd scraper-google-my-business
   python3 scraper_gui.py
   ```
   Luego ve a la pestaña "Configuración"

2. **Compilar para tu plataforma:**
   - Windows: `cd scraper-google-my-business-windows && build_windows.bat`
   - Linux: `cd scraper-google-my-business-linux && ./build_linux.sh`

3. **Distribuir:** Comparte el ejecutable generado con otros usuarios

---

## 🐛 ¿Problemas?

Consulta los README específicos:
- Windows: [scraper-google-my-business-windows/README.md](scraper-google-my-business-windows/README.md)
- Linux: [scraper-google-my-business-linux/README.md](scraper-google-my-business-linux/README.md)
- General: [README_INSTALADORES.md](README_INSTALADORES.md)

---

**Creado por:** Konstantin Koshkarev - [webdesignerk.com](https://webdesignerk.com)
