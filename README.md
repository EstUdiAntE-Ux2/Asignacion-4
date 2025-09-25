En python los arreglos ya vienen con la capacidad de poder usar los metodos, ya que solo tienes que hacer lo siguiente como ejemplo
arreglo = [1,2,3]
arreglo.append/insert(4, 5)/get/index/pop/clear
Pero en esta asignacion hice investigacion y se hicieron los metodos de arrays en forma de funciones y aqui hay detalles que se tienen que explicar
En main.py sale una linea que es if __name__ == "__main__":
Su funcion en python es que dicho bloque se ejecuta solo si es el programa principal y no se podra ejecutar si es importado a otro programa.
por lo tanto si se ejecuta el programa de main, esa sera la primera linea de codigo que va a verificar
otra linea por explicar es en implementaciones.py __init__
Este es un constructor de la clase en python y se ejecuta automaticamente cada vez que se crea un objeto, por ejemplo
lista = listaArreglo(5) llama internamente a ListaArreglo.__init__(lista, 5)
Self: Es una referencia al propio objeto que se esta codificando, por ejemplo en esta linea:
self.capacidad = capacidad
esta linea q  ue se guarda en el objeto (self) un atributo llamado capacidad con el valor que se recibio
None: Es un valor especial de python que significa nada o vacio, en este caso en el arreglo se usa para llenarlo cuando este está vacio, por ejemplo
self.arreglo = [None] * capacidad
Con esto se crea un arreglo del tamaño que se le de pero con huecos vacios
pos: es una variable local que guarda la posicion encontrada al buscar un valor en el arreglo, en el metodo remove se inicia con -1 el cual significa no encontrado y si se encuentra un valor en el ciclo se cambia a ese indice
__str__: Es un método especial de Python que define cómo se representa el objeto en texto cuando se imprime con print.
Otra cosa con este proyecto son las funciones, en python para definir funciones primero se tiene que escribir la linea def seguida del nombre de la funcion y luego se insertan los parametros para termina de definirla con :
ejemplo:
def append(valor):
