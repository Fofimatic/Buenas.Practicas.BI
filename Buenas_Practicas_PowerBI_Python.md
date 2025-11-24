# 📘 Documentación de Buenas Prácticas
## Proyecto: **ETL + Power BI + Python**

Este documento describe la **arquitectura**, **estructura de carpetas**, **estándares**, **flujo operativo** y **buenas prácticas** para desarrollar proyectos ETL destinados a alimentar reportes en Power BI.

---

# 📑 Tabla de Contenido
1. Introducción
2. Objetivo del Proyecto
3. Estructura del Proyecto
4. Descripción Detallada de Carpetas
5. Archivos Raíz Obligatorios
6. Buenas Prácticas de Desarrollo
7. Flujo de Ejecución
8. Lineamientos de Seguridad
9. Checklist para Nuevos Desarrolladores

---

# 1. Introducción
Este repositorio contiene el desarrollo de un proceso automatizado para:
- Descargar información desde fuentes internas o externas.
- Transformarla mediante scripts ETL.
- Prepararla en formato adecuado para Power BI.
- Actualizar y/o publicar un archivo PBIX.

El propósito de esta documentación es estandarizar la forma de construir proyectos de este tipo para que cualquier desarrollador pueda comprender y trabajar en la solución sin fricción.

---

# 2. Objetivo del Proyecto
El desarrollo implementa el siguiente flujo:

1. Descargar datos y almacenarlos en `data/input`.
2. Procesarlos con scripts automáticos del directorio `scripts`.
3. Generar resultados limpios en `data/output`.
4. Actualizar el archivo PBIX asociado.
5. Publicar el reporte en los servicios de Power BI.

---

# 3. Estructura del Proyecto
```
/ (raíz)
├── .venv/                     # Entorno virtual de Python
├── .configs/                  # Configuración del proyecto (JSON, ENV, parámetros)
├── data/
│   ├── input/                 # Archivos fuente sin procesar
│   ├── output/                # Archivos finales listos para Power BI
│   └── temp/                  # Archivos temporales
├── logs/                      # Registros y logs de procesos
├── scripts/                   # Scripts ETL automatizados
├── DOCUMENTACION.md           # Documento técnico extendido
├── README.md                  # Guía rápida de ejecución
├── requirements.txt           # Dependencias del proyecto
├── main.py                    # Orquestador general
└── reporte.pbix               # Archivo Power BI
```

---

# 4. Descripción Detallada de Carpetas

## `.venv/`
Contiene el entorno virtual y no debe subirse a Git.

## `.configs/`
Contiene:
- `.env`
- JSON de parámetros
- configuraciones de API/BD

## `data/input/`
Datos crudos sin procesar.

## `data/output/`
Datos finales del ETL.

## `data/temp/`
Datos temporales que deben ser eliminados al finalizar cada ejecución.

## `logs/`
Logs estructurados del proceso y archivos de bloqueo (locks).

## `scripts/`
Scripts ETL como:
- `01_download.py`
- `02_transform.py`
- `03_load_to_pbix.ps1`

---

# 5. Archivos Raíz Obligatorios
- `requirements.txt`
- `README.md`
- `DOCUMENTACION.md`
- `main.py`
- Archivo `.pbix`

---

# 6. Buenas Prácticas de Desarrollo
- No versionar datos sensibles.
- Limpieza automática de temporales.
- Manejo adecuado de errores.
- Scripts modulares y reutilizables.
- Variables de entorno centralizadas.
- Logs estructurados (ideal JSON).

---

# 7. Flujo de Ejecución
1. Instalar dependencias:
   ```
   pip install -r requirements.txt
   ```
2. Configurar `.configs/.env`
3. Descargar datos
4. Ejecutar:
   ```
   python main.py
   ```
5. Validar `data/output`
6. Actualizar PBIX
7. Publicar en Power BI

---

# 8. Lineamientos de Seguridad
- Nunca incluir secretos en el código.
- Usar gestores seguros para credenciales.
- Evitar subir PBIX con data sensible.
- Usar locks para evitar doble ejecución.

---

# 9. Checklist
- [ ] Crear entorno virtual
- [ ] Configurar `.env`
- [ ] Probar scripts individualmente
- [ ] Ejecutar `main.py`
- [ ] Validar salidas
