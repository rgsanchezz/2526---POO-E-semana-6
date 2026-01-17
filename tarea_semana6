# ============================================
# Programa: Aplicación de POO en Python
# Autor: Raul Gustavo Sanchez Zuñiga
# Descripción: Ejemplo de herencia, encapsulación y polimorfismo
# ============================================

# Clase base
class Empleado:
    def __init__(self, nombre, salario):
        self.nombre = nombre
        self.__salario = salario  # Encapsulación (atributo privado)

    # Método getter para acceder al salario
    def get_salario(self):
        return self.__salario

    # Método setter para modificar el salario
    def set_salario(self, nuevo_salario):
        if nuevo_salario > 0:
            self.__salario = nuevo_salario
        else:
            print("El salario debe ser mayor a 0")

    # Método que será sobrescrito (polimorfismo)
    def calcular_salario(self):
        return self.__salario

    def mostrar_info(self):
        print(f"Empleado: {self.nombre} | Salario: ${self.calcular_salario()}")


# Clase derivada (Herencia)
class EmpleadoAdministrativo(Empleado):
    def __init__(self, nombre, salario, bono):
        super().__init__(nombre, salario)
        self.bono = bono

    # Polimorfismo: sobrescritura del método
    def calcular_salario(self):
        return self.get_salario() + self.bono

    def mostrar_info(self):
        print(
            f"Empleado Administrativo: {self.nombre} | "
            f"Salario Total: ${self.calcular_salario()}"
        )


# Programa principal
if __name__ == "__main__":
    # Creación de objetos
    empleado1 = Empleado("Carlos", 500)
    empleado2 = EmpleadoAdministrativo("Ana", 600, 150)

    # Uso de métodos
    empleado1.mostrar_info()
    empleado2.mostrar_info()

    # Uso de encapsulación
    empleado1.set_salario(550)
    print(f"Nuevo salario de {empleado1.nombre}: ${empleado1.get_salario()}")
