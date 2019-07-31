Guardar información de forma permanente en ficheros externos

#### Ejemplo. Guardar en un fichero externo

Vamos a crear una clase sencilla e instanciando objetos de esta clase que se van a guardar en un fichero externo accesible desde diferentes origenes.

```python
# info_permamente.py
import pickle
class Persona:
        def __init__(self, nombre, genero, edad):
                self.nombre=nombre
                self.genero=genero
                self.edad=edad
                print("Se ha creado correctamente ", self.nombre)

        def __str__(self):
                return "{}{}{}".format(self.nombre, self.genero, self.edad)

class ListaPersonas:

        personas=[]

        def agregarPersona(self,p):
                self.personas.append(p)

        def mostrarPersonas(self):
                for p in self.personas:
                        print(p.nombre)

# Creamos una instancia de la clase ListaPersonas
miLista=ListaPersonas()

# Añadimos 3 personas nuevas a la lista
p=Persona("Otilio","Hombre",35)
miLista.agregarPersona(p)

p=Persona("Ana","Mujer",19)
miLista.agregarPersona(p)

p=Persona("Jebediah","Hombre",41)
miLista.agregarPersona(p)

# Mostramos la lista completa de las personas añadidas
miLista.mostrarPersonas()
```

El mismo ejemplo usando archivo externo

```python
# info_permamente2.py
import pickle
class Persona:
        def __init__(self, nombre, genero, edad):
                self.nombre=nombre
                self.genero=genero
                self.edad=edad
                print("Se ha creado correctamente ", self.nombre)

        def __str__(self):
                return "{}{}{}".format(self.nombre, self.genero, self.edad)

class ListaPersonas:

        personas=[]

        def __init__(self):

                listaPersonas=open("ficheroExterno", "ab+")
                listaPersonas.seek(0)
                try:
                        self.personas=pickle.load(listaPersonas)
                        print("Se cargaron {} personas del fichero externo", format(len(self.personas)))

                except:
                        print("El fichero está vacío")

                finally:
                        listaPersonas.close()
                        del(listaPersonas)

        def agregarPersona(self,p):
                self.personas.append(p)

        def mostrarPersonas(self):
                for p in self.personas:
                        print(p.nombre)

        def guardarPersonasFicheroExterno(self):
                listaDePersonas=open("ficheroExterno","wb")
                pickle.dump(self.personas, listaDePersonas)
                listaDePersonas.close()
                del(listaDePersonas)


miLista=ListaPersonas()

p=Persona("Amaia","Femenino",45)

miLista.agregarPersona(p)

miLista.guardarPersonasFicheroExterno()

```

----
https://www.youtube.com/watch?v=J3qvf1fTCsU&list=PLU8oAlHdN5BlvPxziopYZRd55pdqFwkeS&index=41
