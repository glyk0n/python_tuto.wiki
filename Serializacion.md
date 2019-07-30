La serialización consiste en guardar en un fichero externo una colección, diccionario u objeto, codificado en modo binario.

Para poder serializar debemos usar una biblioteca de python llamada __Pickle__.

* Método dump(): volcado de datos al fichero binario externo
* Método load(): carga de datos desde el fichero binario externo

#### Ejemplo. Guardar en un fichero externo una lista de nombres

```python
# trabajo_serialización.py
import pickle

lista_nombres=["Oliverio","Jonathan","Jennifer","Olaya"]

# wb (=Write Binary)
fichero_binario=open("lista_nombres","wb")

# Volcado de la lista al fichero externo
pickle.dump(lista_nombres, fichero_binario)

# Cerrar en fichero
fichero_binario.close()

# Borrarlo de la memoria
del(fichero_binario)
```

#### Ejemplo. Recuperar desde un fichero externo una lista de nombres

```python
# trabajo_serialización2.py
import pickle

# rb (=Read Binary)
fichero=open("lista_nombres","rb")

# cargamos en una variable
lista=pickle.load(fichero)

# Comprobamos que es accesible en la variable
print(lista)
```


----
https://www.youtube.com/watch?v=SOimkkfQIOM&list=PLU8oAlHdN5BlvPxziopYZRd55pdqFwkeS&index=39

