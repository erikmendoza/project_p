# Pizza Sales Project

Proyecto de ejemplo de Data Engineering para analizar ventas de pizzería.

## Estructura

- `config/settings.yaml` → rutas y configuración
- `data/raw/` → datos originales (.gitkeep)
- `data/processed/` → datos procesados (.gitkeep)
- `data/external/` → datos externos (.gitkeep)
- `etl/` → scripts ETL
- `notebooks/` → notebooks exploratorios
- `tests/` → pruebas
- `requirements.txt` → librerías necesarias

> `logs/` y `outputs/` se crean automáticamente, no se versionan.

## Instrucciones

1. Crear entorno virtual:
```bash
python3 -m venv venv
source venv/bin/activate

