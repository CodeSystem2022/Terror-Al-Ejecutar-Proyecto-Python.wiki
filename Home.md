# Sistema de Facturación para Restaurante utilizando Tkinter

### Introducción:
El Sistema de Facturación para Restaurante es una aplicación desarrollada en Python utilizando la biblioteca Tkinter y conexión a base de datos Mysql. Este sistema permite a los usuarios seleccionar y registrar los productos y servicios consumidos por los clientes, calcular el total de la factura, generar un recibo y guardar los detalles de la transacción en un archivo de texto.

### Descripción del código:
El código comienza importando los módulos necesarios, como Tkinter para la interfaz gráfica de usuario, random para generar números aleatorios y datetime para obtener la fecha y hora actuales. También se importan filedialog y messagebox para la funcionalidad de guardar el recibo y mostrar mensajes de información al usuario.

A continuación, se declaran varias variables y listas que se utilizarán en el sistema, como 'operador' para almacenar las operaciones ingresadas en la calculadora, 'precios_comida' para los precios de los alimentos, 'precios_bebidas' para los precios de las bebidas y 'precios_postres' para los precios de los postres.

Luego, se definen varias funciones que serán utilizadas en la aplicación:

**click_boton(numero):** Esta función se ejecuta cuando se hace clic en un botón numérico de la calculadora. Concatena el número presionado al operador existente y actualiza el visor de la calculadora.

**borrar():** Esta función se ejecuta cuando se hace clic en el botón de borrado en la calculadora. Reinicia el operador y borra el contenido del visor.

**obtener_resultado():** Esta función se ejecuta cuando se hace clic en el botón de igual en la calculadora. Calcula el resultado de la operación ingresada, muestra el resultado en el visor y reinicia el operador.

**revisar_check():** Esta función se ejecuta cuando se marca o desmarca una casilla de verificación en los paneles de comida, bebida o postres. Actualiza el estado de los cuadros de entrada correspondientes según las casillas marcadas.

**total():** Esta función se ejecuta cuando se hace clic en el botón 'Total'. Calcula el subtotal de la comida, bebida y postres seleccionados, así como los impuestos y el total. Actualiza las variables correspondientes.

**recibo():** Esta función se ejecuta cuando se hace clic en el botón 'Recibo'. Genera un recibo con los detalles de los productos seleccionados, sus cantidades y costos, así como el subtotal, impuestos y total. Muestra el recibo en el visor de recibo.

**guardar():** Esta función se ejecuta cuando se hace clic en el botón 'Guardar'. Guarda el contenido del visor de recibo en un archivo de texto seleccionado por el usuario.

**resetear():** Esta función se ejecuta cuando se hace clic en el botón 'Resetear'. Restablece todos los valores y configuraciones a su estado inicial.

Después de definir las funciones, se crea una instancia de la clase Tk para iniciar la aplicación y se configuran las propiedades de la ventana, como tamaño, título y color de fondo.

A continuación, se crean varios paneles y etiquetas para la interfaz gráfica. Estos paneles se organizan utilizando la gestión de geometría grid.

Se generan los elementos de la interfaz gráfica para las opciones de comida, bebida y postres utilizando bucles y las listas previamente definidas de precios. Cada elemento consiste en una casilla de verificación, una etiqueta con el nombre del producto y un cuadro de entrada para la cantidad.

Se crean botones y etiquetas adicionales para la calculadora, el visor de resultados y el visor de recibo.

Finalmente, se llama al método mainloop() para ejecutar la aplicación y mantenerla en funcionamiento hasta que el usuario la cierre.

### Conclusión:

El Sistema de Facturación para Restaurante utilizando Tkinter es una aplicación eficiente y fácil de usar que permite a los usuarios calcular el total de la factura de los clientes, generar recibos y guardar los detalles de las transacciones. Este código proporciona una base sólida para desarrollar sistemas de facturación más complejos y personalizados para restaurantes y establecimientos similares.
