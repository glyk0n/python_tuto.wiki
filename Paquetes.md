Directorios donde se almacenan los módulos relacionados entre sí.

Sirve para organizar y reutilizar los módulos.

#### Crear un paquete

Crear una carpeta con un archivo __init__.py en su interior. Por ejemplo, dentro de la carpeta _calculos_ crearemos el archivo _calculos_generales.py_.

Utilizar el módulo desde un archivo situado en la raíz del proyecto:

```python
# Usar la función sumar
from calculos.calculos_generales import sumar

# Usar todas las funciones del archivo. Menos eficiente.
from calculos.calculos_generales import *
```







----
https://www.youtube.com/watch?v=nRieWujis4s&list=PLU8oAlHdN5BlvPxziopYZRd55pdqFwkeS&index=35

