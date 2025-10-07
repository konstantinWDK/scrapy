# 📝 Notas para Subir a GitHub

## 📦 Estructura Lista para GitHub

Ya tienes todo organizado para subir a tu repositorio. Aquí está lo que debes hacer:

## 🚀 Pasos para Subir

### 1. Compilar para Windows (Necesitas hacerlo en Windows)

Cuando estés en un PC con Windows:

```cmd
cd scraper-google-my-business-windows
build_windows.bat
```

El script automáticamente copiará el .exe a la carpeta `compilado/`

### 2. Los Archivos de Linux Ya Están Listos

✅ Ya compilaste y tienes el ejecutable en:
`scraper-google-my-business-linux/compilado/GoogleMyBusinessScraper`

### 3. Subir a GitHub

```bash
# Si aún no has inicializado git
cd /home/wdk/Documentos/scrapy
git init

# Agregar todos los archivos
git add .

# Hacer commit
git commit -m "Instaladores portátiles para Windows y Linux con configuración visual de API"

# Conectar con tu repositorio remoto
git remote add origin https://github.com/TU_USUARIO/TU_REPOSITORIO.git

# Subir a GitHub
git push -u origin main
```

## 📂 ¿Qué Se Subirá?

### ✅ SE SUBIRÁ (incluido en git):

**Código fuente:**
- `scraper-google-my-business/scraper_gui.py`
- `scraper-google-my-business/requirements.txt`
- `scraper-google-my-business/README.md`

**Scripts de compilación:**
- `scraper-google-my-business-windows/build_windows.bat`
- `scraper-google-my-business-windows/scraper.spec`
- `scraper-google-my-business-linux/build_linux.sh`
- `scraper-google-my-business-linux/scraper.spec`

**Instaladores compilados:**
- `scraper-google-my-business-windows/compilado/GoogleMyBusinessScraper.exe` (cuando lo compiles)
- `scraper-google-my-business-windows/compilado/INSTRUCCIONES_INSTALACION.md`
- `scraper-google-my-business-linux/compilado/GoogleMyBusinessScraper` ✅
- `scraper-google-my-business-linux/compilado/INSTRUCCIONES_INSTALACION.md` ✅

**Documentación:**
- `README_GITHUB.md` (úsalo como README.md principal)
- `GUIA_RAPIDA.md`
- Todos los otros READMEs

### ❌ NO SE SUBIRÁ (ignorado por .gitignore):

- `build/` (archivos temporales)
- `dist/` (solo se sube `compilado/`)
- `venv/` (entornos virtuales)
- `google_api_key.txt` (tu API key personal)
- `__pycache__/` (cache de Python)
- Archivos de sistema (`.DS_Store`, `Thumbs.db`, etc.)

## 🔒 Seguridad

**IMPORTANTE:** Verifica que tu API Key NO esté en el código antes de subir:

```bash
# Buscar API keys en el código
grep -r "AIza" scraper-google-my-business/*.py

# Si encuentra algo, elimínalo antes de subir
```

Tu archivo `google_api_key.txt` YA está ignorado por `.gitignore`, así que no se subirá.

## 📝 Renombrar README Principal

Para que GitHub muestre correctamente el README:

```bash
# Usar README_GITHUB.md como README principal
mv README_GITHUB.md README.md

# O copiar el contenido
cp README_GITHUB.md README.md
```

## 🎯 Releases en GitHub

Para facilitar las descargas, crea un Release:

1. Ve a tu repositorio en GitHub
2. Click en "Releases" > "Create a new release"
3. Tag: `v1.0.0`
4. Título: `Versión 1.0 - Instaladores Portátiles`
5. Descripción: Copia del README_GITHUB.md
6. Adjunta los ejecutables:
   - `GoogleMyBusinessScraper.exe` (Windows)
   - `GoogleMyBusinessScraper` (Linux)

## 📊 Tamaño de los Archivos

Los ejecutables son grandes porque incluyen Python completo:

- **Linux:** ~14 MB
- **Windows:** ~20-30 MB (estimado)

GitHub permite archivos de hasta 100 MB, así que no hay problema.

### Si GitHub rechaza el tamaño:

Usa Git LFS (Large File Storage):

```bash
# Instalar Git LFS
git lfs install

# Trackear ejecutables grandes
git lfs track "*/compilado/GoogleMyBusinessScraper*"

# Agregar .gitattributes
git add .gitattributes

# Continuar normalmente
git add .
git commit -m "Agregar ejecutables con Git LFS"
git push
```

## 📸 Mejoras Opcionales

### 1. Agregar Screenshots

Crea una carpeta `screenshots/` con capturas de:
- Interfaz principal
- Pestaña de configuración
- Resultados del scraping

### 2. Agregar Badges al README

```markdown
![Python](https://img.shields.io/badge/python-3.7+-blue.svg)
![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20Linux-lightgrey)
![License](https://img.shields.io/badge/license-MIT-green.svg)
```

### 3. Agregar Video Demo

Sube un video a YouTube mostrando:
1. Descarga del instalador
2. Instalación
3. Configuración de API Key
4. Scraping de ejemplo

## 🔄 Actualizar Ejecutables

Cuando hagas cambios en el código:

```bash
# 1. Modificar código fuente
# 2. Recompilar
cd scraper-google-my-business-linux
./build_linux.sh

# 3. El ejecutable se actualiza automáticamente en compilado/

# 4. Commit y push
git add scraper-google-my-business-linux/compilado/
git commit -m "Actualizar ejecutable Linux v1.1"
git push
```

## 📋 Checklist Final Antes de Subir

- [ ] Ejecutable de Linux compilado ✅
- [ ] Ejecutable de Windows compilado (hacer en Windows)
- [ ] README_GITHUB.md renombrado a README.md
- [ ] Verificar que no hay API Keys en el código
- [ ] Probar ejecutables en sistemas limpios
- [ ] Screenshots agregados (opcional)
- [ ] .gitignore configurado correctamente ✅
- [ ] Documentación completa y sin errores
- [ ] Commit con mensaje descriptivo
- [ ] Push a GitHub
- [ ] Crear Release con ejecutables

## 🌟 Promoción

Una vez subido, comparte tu proyecto:

1. **Reddit:** r/Python, r/webscraping
2. **Twitter/X:** Con hashtags #Python #WebScraping
3. **LinkedIn:** Como proyecto personal
4. **Tu web:** webdesignerk.com

---

**¡Listo para subir!** 🚀

Cuando hayas compilado en Windows, simplemente sube todo con:
```bash
git add .
git commit -m "Instaladores completos Windows + Linux"
git push
```
