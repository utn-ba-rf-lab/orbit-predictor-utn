# orbit-predictor-utn
Repositorio para el código python basado en Orbit-predictor, para la previsión de pasadas automática.


# Orbit Predictor UTN
Repositorio para el código python basado en Orbit-predictor, para la previsión de pasadas automáticas.


# PassRepository & Observers

Sistema para gestionar y observar pasadas satelitales mediante un repositorio central y distintos observers (archivo, API, etc.).  
Permite centralizar el estado de las pasadas y notificar a múltiples salidas de forma consistente.

---

## Instalación

### Requisitos
- Python 3.10 o superior
- Librerías estándar (`argparse`, `logging`, `json`)

### Pasos
```bash
git clone https://github.com/utn-ba-rf-lab/orbit-predictor-utn.git
cd tu-repo
pip install -r requirements.txt


## Modos de uso

El sistema puede ejecutarse en modos distintos:

1. **[Modo desarrollo]**  
python tracker.py --dev


1. **[Modo archivodesarrollo]**  
   Exporta las pasadas a un archivo JSON.  
   ```bash
   python tracker.py --file passes.json

python tracker.py --api 9025
python tracker.py --api 9025 0.0.0.0
python tracker.py --file passes.json