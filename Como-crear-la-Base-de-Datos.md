# Configuración de la base de datos
Para que el Sistema de Facturación para Restaurante funcione correctamente, es necesario configurar la base de datos y las tablas correspondientes. Sigue los pasos a continuación para crear la base de datos y la tabla necesarias:

1. **Instalación de MySQL:** Descarga e instala MySQL en tu sistema operativo. Puedes encontrar el instalador oficial en el sitio web de MySQL [aquí](https://dev.mysql.com/downloads/installer/).

2. **Inicio del servidor:** Inicia el servidor MySQL siguiendo las instrucciones específicas de tu sistema operativo.

3. **Acceso a la línea de comandos de MySQL:** Abre una terminal o símbolo del sistema y ejecuta el siguiente comando para acceder a la línea de comandos de MySQL:

`mysql -u root -p`

Se te solicitará que ingreses la contraseña de root. Introdúcela para acceder a la línea de comandos de MySQL.

4. **Creación de la base de datos:** Ejecuta el siguiente comando para crear la base de datos "facturacion":

`CREATE DATABASE facturacion;`

5. **Creación de la tabla:** Ejecuta el siguiente comando para crear la tabla "facturas" con las columnas "id", "subtotal", "total" e "impuesto":

`USE facturacion;
CREATE TABLE facturas (
    id INT AUTO_INCREMENT PRIMARY KEY,
    subtotal DECIMAL(10, 2),
    total DECIMAL(10, 2),
    impuesto DECIMAL(10, 2)
);`

Esto creará la tabla "facturas" con las columnas necesarias para almacenar los datos.

Una vez que hayas seguido estos pasos, la base de datos y la tabla estarán creadas y podrás utilizar el código proporcionado para interactuar con la base de datos "facturacion". Asegúrate de tener la configuración de conexión correcta en el código, incluyendo el nombre de usuario, contraseña y nombre de la base de datos en el objeto conexion en el método __init__ de la clase DAO.1. 1. 1. 