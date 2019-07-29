Son archivos con extensión .py .pyc (Python compilado) ó archivos escritos en C para CPython que poseen su propio espacio de nombres y que puede contener variables, funciones, clases e incluso otros módulos.

Sirve para organizar y reutilizar código (modularización y reutilización)

#### Crear un módulo

Crear un archivo con extensión .py

```python
# funciones_matematicas.py

def sumar(op1,op2):
	print("El resultado de la suma es: ", op1+op2)
def restar(op1,op2):
	print("El resultado de la suma es: ", op1-op2)
def multiplicar(op1,op2):
	print("El resultado de la suma es: ", op1*op2)
```

Creamos un nuevo archivo llamado __uso_funciones.py__ en el que importamos el contenido del módulo 'funciones_matematicas.py' creado anteriormente.

Para realizar la importación debemos utilizar la nomenclatura del punto

```python
# Importar funciones_matematicas.py
import funciones_matematicas

funciones_matematicas.sumar(7,5)
```

Para simplificar la importación podemos importar cada función por separado
(El objetivo de hacer esto es optimizar el espacio utilizado)

```python
# Importar sumar desde funciones_matematicas.py
from funciones_matematicas import sumar

sumar(7,5)
```

Y podemos importar todas en bloque
(Ocupa mayor espacio, es menos optimo)

```python
# Importar todo desde funciones_matematicas.py
from funciones_matematicas import *

sumar(7,5)
restar(7,5)
multiplicar(7,5)
```





----

__[Back to Home](wiki/Home)__

https://www.youtube.com/watch?v=t93x-vnFvP4&list=PLU8oAlHdN5BlvPxziopYZRd55pdqFwkeS&index=34
