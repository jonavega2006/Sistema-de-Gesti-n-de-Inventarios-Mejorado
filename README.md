# Sistema-de-Gesti-n-de-Inventarios-Mejorado
Repositorio creado para almacenar y gestionar mis proyectos y ejercicios de programación
import os

class Inventario:
    def _init_(self, archivo="inventario.txt"):
        self.archivo = archivo
        self.productos = {}
        self.cargar_inventario()

    def cargar_inventario(self):
        """Carga productos desde el archivo de texto."""
        try:
            if os.path.exists(self.archivo):
                with open(self.archivo, "r", encoding="utf-8") as f:
                    for linea in f:
                        codigo, nombre, cantidad, precio = linea.strip().split(",")
                        self.productos[codigo] = {
                            "nombre": nombre,
                            "cantidad": int(cantidad),
                            "precio": float(precio)
                        }
                print("✔ Inventario cargado correctamente.")
            else:
                print("⚠ No existe archivo de inventario, se creará al guardar.")
        except Exception as e:
            print(f"❌ Error al cargar inventario: {e}")

    def guardar_inventario(self):
        """Guarda los productos en el archivo."""
        try:
            with open(self.archivo, "w", encoding="utf-8") as f:
                for codigo, datos in self.productos.items():
                    f.write(f"{codigo},{datos['nombre']},{datos['cantidad']},{datos['precio']}\n")
            print("✔ Inventario guardado exitosamente.")
        except Exception as e:
            print(f"❌ Error al guardar inventario: {e}")

    def agregar_producto(self, codigo, nombre, cantidad, precio):
        """Agrega o actualiza un producto en el inventario."""
        if codigo in self.productos:
            print(f"⚠ El producto con código {codigo} ya existe. Se actualizará la información.")
        self.productos[codigo] = {"nombre": nombre, "cantidad": cantidad, "precio": precio}
        self.guardar_inventario()

    def eliminar_producto(self, codigo):
        """Elimina un producto usando su código único."""
        if codigo in self.productos:
            del self.productos[codigo]
            self.guardar_inventario()
            print(f"✔ Producto {codigo} eliminado correctamente.")
        else:
            print("⚠ Producto no encontrado.")

    def mostrar_inventario(self):
        """Muestra todos los productos del inventario."""
        if not self.productos:
            print("📦 Inventario vacío.")
        else:
            print("\n📋 Inventario actual:")
            print("Código | Nombre | Cantidad | Precio")
            print("-" * 40)
            for codigo, datos in self.productos.items():
                print(f"{codigo} | {datos['nombre']} | {datos['cantidad']} | ${datos['precio']}")

# -------------------- PROGRAMA PRINCIPAL --------------------
def menu():
    inv = Inventario()

    while True:
        print("\n===== MENÚ INVENTARIO =====")
        print("1. Mostrar inventario")
        print("2. Agregar producto")
        print("3. Eliminar producto")
        print("4. Salir")
        opcion = input("Seleccione una opción: ")

        if opcion == "1":
            inv.mostrar_inventario()
        elif opcion == "2":
            codigo = input("Código único del producto: ")
            nombre = input("Nombre: ")
            try:
                cantidad = int(input("Cantidad: "))
                precio = float(input("Precio: "))
                inv.agregar_producto(codigo, nombre, cantidad, precio)
            except ValueError:
                print("❌ Error: Cantidad y precio deben ser números.")
        elif opcion == "3":
            codigo = input("Código del producto a eliminar: ")
            inv.eliminar_producto(codigo)
        elif opcion == "4":
            print("👋 Cerrando el sistema...")
            break
        else:
            print("⚠ Opción no válida, intente de nuevo.")

if _name_ == "_main_":
    menu()
