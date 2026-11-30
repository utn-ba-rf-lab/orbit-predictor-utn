# Orbit Predictor UTN
Repositorio del código Python para la previsión de pasadas automáticas basado en la biblioteca Orbit-predictor.
El presente desarrollo se enmarca en un Proyecto de Investigación y Desarrollo (PID) en el ámbito de la UTN-FRBA. 

## Instalación

### Requisitos
- Python 3.10 o superior
- Librerías estándar (`argparse`, `logging`, `json`)

### Pasos
```bash
git clone https://github.com/utn-ba-rf-lab/orbit-predictor-utn.git
cd orbit-predictor-utn
```

Se recomienda utilizar un entorno virtual de Python:
```bash
python -m venv .venv
```
Activar el entorno virtual y luego:

```bash
pip install -r requirements.txt
```

## Estructura

- **tracker**: es el módulo principal del sistema. Coordina el cálculo de las pasadas; detecta y resuelve solapamientos mediante criterios de prioridad y elevación; y planifica la ejecución asíncrona del script asociado a cada satélite.
+ **fetcher**: gestiona la descarga y actualización de los datos de los satélites de las fuentes configuradas.
- **loader**: carga la configuración de los satélites, procesando la información descargada y disponibilizando los predictores.
+ **custom_classes**: contiene las clases envolventes para extender las funcionalidades de los predictores y las pasadas.
- **data_layer**: implementa la disponibilización y exposición de datos mediante un repositorio, observadores y una API.
+ **orbit_cli_passes**: interfaz de línea de comandos para consultar las pasadas almacenadas en el archivo JSON.
- **utils**: incluye funciones auxiliares utilizadas en módulos del sistema.

## Patrones de Diseño

Patrones de Diseño utilizados en el Proyecto:

- **Singleton**: es un patrón de diseño creacional. Permite asegurar que una clase tenga una única instancia.
+ **Decorator**: es un patrón de diseño estructural. Permite añadir funcionalidades a objetos envolviéndolos en otros, sin modificar su clase original.
- **Repository**: centraliza el acceso y la gestión de los datos, desacoplando a los componentes que los utilizan de cómo se almacenan y obtienen.
+ **Observer**: es un patrón de diseño de comportamiento. Permite definir un mecanismo de suscripción para notificar a varios objetos sobre cualquier evento que le suceda al objeto que están observando.

Más información sobre Patrones de Diseño en:
https://refactoring.guru/es/design-patterns

## Modos de uso
### El sistema puede ejecutarse en modos distintos:

1. **Modo Desarrollo**  
    El sistema se ejecuta reduciendo el tiempo de espera entre las pasadas satelitales.

    ```
    python tracker.py --dev
    ```

2. **Modo Debug**  
    Se muestran los logs a nivel debug, lo que permite visualizar información detallada de depuración del sistema.
    ```
    python tracker.py --debug
    ```

### Permite argumentos adicionales:

3. **Exportación en Archivo**

    Exporta las pasadas a un archivo JSON - Por defecto exporta en el archivo passes_outfile.json
    ```
    python tracker.py --file
    ```

    Admite como argumento opcional el archivo de exportación:

    ```
    python tracker.py --file passes.json
    ```

4. **API**  
    ```
    python tracker.py --api PUERTO [HOST]
    ```
    Consideraciones sobre los argumentos:
    - PUERTO: obligatorio
    - HOST: opcional

    Por defecto, se inicia en localhost:
    ```
    python tracker.py --api 9025
    ```
    Ejemplo con argumento opcional:
    ```
    python tracker.py --api 9025 0.0.0.0
    ```
    #### Endpoints Disponibles

    - **/passes**: lista todas las pasadas futuras.
    + **/passes/past**: lista todas las pasadas anteriores.
    - **/passes/next**: devuelve la próxima pasada.
    + **/passes/last**: devuelve la última pasada registrada

    Los cuatro admiten filtros opcionales:

    + **sate_id**: identificador numérico del satélite.
    - **sate_name**: nombre o coincidencia parcial del satélite.  
        (El caracter * funciona como comodín - significa 0, 1 o más caracteres)  

    Ejemplos:
    ```
    /passes?sate_id=25544
    /passes/past?sate_name=NOAA
    /passes/past?sate_name=NOAA* (devuelve los que comienzan con NOAA)
    /passes/past?sate_name=*NOAA* (devuelve los que contienen NOAA)
    ```

### Se pueden utilizar todos los argumentos en conjunto:

Ejemplo en producción:
```
python tracker.py --dev --debug --file passes.json --api 9025 0.0.0.0
```
