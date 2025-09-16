# ejercicios
<?php
for ($i = 1; $i <= 50; $i++) {
    if ($i % 3 == 0 && $i % 5 == 0) {
        echo "BuzzWoof\n";
    } elseif ($i % 3 == 0) {
        echo "Buzz\n";
    } elseif ($i % 5 == 0) {
        echo "Woof\n";
    } else {
        echo $i . "\n";
    }
}
?>
java
public class BuzzWoof {
    public static void main(String[] args) {
        for (int i = 1; i <= 50; i++) {
            if (i % 3 == 0 && i % 5 == 0) {
                System.out.println("BuzzWoof");
            } else if (i % 3 == 0) {
                System.out.println("Buzz");
            } else if (i % 5 == 0) {
                System.out.println("Woof");
            } else {
                System.out.println(i);
            }
        }
crud
<?php
// Conexión a MySQL
$conexion = new mysqli("localhost", "root", "", "empresa");

// Insertar
$conexion->query("INSERT INTO usuarios (nombre, correo) VALUES ('Juan Pérez', 'juan@test.com')");

// Leer
$resultado = $conexion->query("SELECT * FROM usuarios");
while ($fila = $resultado->fetch_assoc()) {
    echo $fila['id'] . " - " . $fila['nombre'] . " - " . $fila['correo'] . "\n";
}

// Actualizar
$conexion->query("UPDATE usuarios SET nombre='Juan Actualizado' WHERE id=1");

// Eliminar
$conexion->query("DELETE FROM usuarios WHERE id=1");

$conexion->close();
?>
lista nombres
import java.util.ArrayList;
import java.util.Scanner;

public class ListaNombres {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        ArrayList<String> nombres = new ArrayList<>();

        System.out.println("Ingrese 3 nombres:");

        for (int i = 0; i < 3; i++) {
            String nombre = scanner.nextLine();
            nombres.add(nombre);
        }

        System.out.println("Los nombres ingresados son:");
        for (String n : nombres) {
            System.out.println(n);
        }

        scanner.close();
    }
}

sql
CREATE DATABASE IF NOT EXISTS empresa;
USE empresa;

CREATE TABLE empleados (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(50),
    puesto VARCHAR(50),
    salario DECIMAL(10,2)
);

INSERT INTO empleados (nombre, puesto, salario) VALUES
('Ana López', 'Desarrolladora', 750.00),
('Carlos Pérez', 'Tester', 500.00),
('María García', 'Diseñadora', 600.00);

SELECT * FROM empleados;
SELECT * FROM empleados WHERE salario > 600;
tabla usuarios
CREATE DATABASE IF NOT EXISTS empresa;
USE empresa;

CREATE TABLE usuarios (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(50),
    correo VARCHAR(100)
);

        
    }
}
