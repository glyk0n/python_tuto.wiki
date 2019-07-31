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

#### Ejemplo. Serializar Objetos

A partir de un objeto creado:

```python
# Objeto: Vehiculo
class Vehiculo():
	def __init__(self,marca,modelo):
		self.marca=marca
		self.modelo=modelo
		self.enmarcha=False
		
	def arrancar(self):
		self.enmarcha=True
		
	def frenar(self):
		self.enmarcha=False
		
	def estado(self):
		print ("Marca: ", self.marca, "\nModelo: ", self.modelo, "\nEstado: ", self.enmarcha)
```

Se ha importado la librería Pickle y se han creado un par de objetos:

```python
# Fichero: uso.py
from Vehiculo import Vehiculo
import Pickle

coche1=Vehiculo("Seat","León")
coche2=Vehiculo("Peugeot","308")
coche3=Vehiculo("Porsche","Panamera")

# Metemos los objetos en una colección
coches=[coche1, coche2, coche3]

# Creamos una variable en la que introducimos los ficheros serializados
fichero=open("loscoches","wb")

pickle.dump(coches,fichero)

fichero.close

del(fichero)

```

Para realziar el proceso inverso

```python
# Fichero: lectura.py

ficheroApertura=open("loscoches", "rb")

misCoches=pickle.load(ficheroApertura)

ficheroApertura.close()

for c in misCoches:
	print(c.marca)
```

----
https://www.youtube.com/watch?v=SOimkkfQIOM&list=PLU8oAlHdN5BlvPxziopYZRd55pdqFwkeS&index=39
https://www.youtube.com/watch?v=CkfDnMC79b4&list=PLU8oAlHdN5BlvPxziopYZRd55pdqFwkeS&index=40
