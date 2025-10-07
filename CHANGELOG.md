# Changelog

Todos los cambios notables del proyecto se documentarán en este archivo.

El formato está basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.0.0/),
y este proyecto adhiere a [Versionado Semántico](https://semver.org/lang/es/).

---

## [1.1.0] - 2025-10-06

### 🆕 Añadido
- **Cifrado seguro de API Key con AES-256**
  - La API Key ahora se guarda cifrada en `.gmb_config.enc`
  - Utiliza criptografía basada en identificador único de la máquina
  - Compatible con Windows y Linux

- **Persistencia automática de configuración**
  - La API Key se carga automáticamente al iniciar la aplicación
  - No es necesario volver a introducir la clave en cada sesión

- **Pestaña de Configuración mejorada**
  - Interfaz visual para gestionar la API Key
  - Botón para mostrar/ocultar la clave
  - Indicador de estado (configurada/no configurada)
  - Opción para importar desde archivo .txt

- **Compatibilidad retroactiva**
  - Detecta archivos `google_api_key.txt` legacy
  - Sugiere migración al sistema cifrado
  - Mantiene funcionamiento con archivos antiguos

### 🔒 Seguridad
- Implementado cifrado AES-256 para almacenamiento de API Key
- Derivación de clave usando PBKDF2 con 100,000 iteraciones
- Protección basada en características únicas de la máquina

### 📚 Documentación
- Actualizado README.md con instrucciones de v1.1.0
- Creado INSTRUCCIONES_COMPILACION_WINDOWS.md
- Añadido este CHANGELOG

### 🔧 Técnico
- Añadida dependencia: `cryptography>=41.0.0`
- Nueva clase `SecureConfig` para gestión de configuración cifrada
- Métodos actualizados: `save_api_key()`, `load_api_key()`, `clear_api_key()`

---

## [1.0.0] - 2025-05-11

### 🎉 Versión Inicial

#### Características principales
- **Interfaz gráfica con Tkinter**
  - Pestaña de Scraper con configuración completa
  - Pestaña de Gestión de Archivos
  - Sistema de pestañas organizado

- **Scraping de Google My Business**
  - Búsqueda mediante Google Places API
  - Extracción de múltiples campos configurables
  - Soporte para múltiples resultados y paginación

- **Gestión de datos**
  - Exportación a JSON y CSV
  - Detección automática de duplicados por place_id
  - Scraping incremental
  - Vista previa de archivos

- **Campos extraíbles**
  - Título/Nombre del negocio
  - Teléfono
  - Sitio web
  - Dirección
  - Rating
  - Total de reseñas
  - Place ID
  - Horarios de apertura
  - Nivel de precios
  - Email (experimental, desde sitio web)

- **Control de scraping**
  - Delays configurables entre peticiones
  - Sistema de lotes para evitar límites
  - Límite máximo de resultados
  - Botones Iniciar/Detener/Reiniciar

- **Seguridad básica**
  - Soporte para variables de entorno
  - Archivo de configuración local
  - .gitignore para proteger credenciales

- **Normalización de nombres**
  - Nombres de archivo automáticos
  - Conversión a minúsculas
  - Eliminación de caracteres especiales
  - Reemplazo de espacios por guiones

---

## Roadmap Futuro

### [1.2.0] - Planificado
- [ ] Soporte para múltiples cuentas de API
- [ ] Programación de scraping automático
- [ ] Exportación a Excel (.xlsx)
- [ ] Filtros avanzados de búsqueda
- [ ] Dashboard con estadísticas

### [1.3.0] - Planificado
- [ ] Base de datos SQLite integrada
- [ ] Búsqueda en archivos guardados
- [ ] Comparación entre scraping diferentes
- [ ] Gráficas de análisis de datos

---

## Tipos de cambios
- `Añadido` para funcionalidades nuevas.
- `Cambiado` para cambios en funcionalidades existentes.
- `Obsoleto` para funcionalidades que se eliminarán en próximas versiones.
- `Eliminado` para funcionalidades eliminadas.
- `Arreglado` para corrección de errores.
- `Seguridad` en caso de vulnerabilidades.

---

**Mantenido por:** Konstantin Koshkarev
**Web:** [webdesignerk.com](https://webdesignerk.com)
