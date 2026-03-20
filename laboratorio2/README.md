# laboratorio
Laboratorio 1 – Segundo Cómputo (Vue.js)
1. Situación problemática

En muchos pequeños negocios (tiendas, pupuserías o ventas escolares) los encargados suelen llevar el control de pedidos de forma manual en papel. Esto provoca errores al calcular el total, pérdida de información o desorden al registrar varios pedidos. Para solucionar este problema se propone desarrollar una aplicación web sencilla de registro de pedidos, donde el usuario pueda escribir el nombre del producto, la cantidad y el precio. El sistema permitirá agregar productos a una lista y calcular automáticamente el total del pedido.

Sector al que va dirigido
Pequeños negocios
Emprendedores
Tiendas escolares
Ventas de comida
Funciones del sistema
Ingresar nombre del producto
Ingresar cantidad
Ingresar precio
Agregar productos a una lista
Mostrar todos los productos agregados
Calcular el total del pedido
Validar que los campos no estén vacíos

3. Respuestas para el README
¿Qué es Vue.js y cuál es su función dentro de la página web desarrollada?
Vue.js es un framework progresivo de JavaScript que se utiliza para construir interfaces de usuario interactivas. Permite conectar los datos del programa con los elementos del HTML de forma reactiva. En esta aplicación se utilizó para manejar los datos del formulario, agregar productos a la lista y actualizar automáticamente el total mostrado en la pantalla.


¿Qué variables reactivas utilizó en su aplicación y cuál es la función de cada una?
Las variables reactivas utilizadas fueron:
producto: almacena el nombre del producto ingresado por el usuario.
cantidad: guarda la cantidad del producto.
precio: guarda el precio del producto.
pedidos: arreglo donde se almacenan todos los productos agregados.
total: calcula el total acumulado de todos los productos.
error: muestra un mensaje cuando algún campo está vacío.

Diferencia entre v-bind y v-model
v-bind se utiliza para enlazar atributos de HTML con datos de Vue de forma dinámica.
v-model permite crear un enlace bidireccional entre un input y una variable, lo que significa que cuando el usuario escribe algo, la variable se actualiza automáticamente.

Ejemplo de evento utilizado en la aplicación
Se utilizó el evento v-on:click en el botón "Agregar" para ejecutar la función agregarProducto() cuando el usuario hace clic.

¿Para qué se utilizó v-for?
La directiva v-for se utilizó para recorrer el arreglo de pedidos y mostrar cada producto agregado dentro de una lista en la página web.

¿En qué situación se utilizó v-if?
La directiva v-if se utilizó para mostrar un mensaje de error cuando el usuario intenta agregar un producto sin completar todos los campos del formulario.



¿Cómo se realiza la validación de datos?
La validación se realiza dentro de la función agregarProducto(), verificando si los campos producto, cantidad o precio están vacíos. Si alguno está vacío se muestra un mensaje de error y no se agrega el producto, la validación es importante porque evita que el sistema procese datos incompletos o incorrectos, lo que podría causar errores en el funcionamiento de la aplicación.
