<script setup>
import { ref } from "vue"

// VARIABLES REACTIVAS
const producto = ref("")
const cantidad = ref("")
const precio = ref("")
const pedidos = ref([])
const total = ref(0)
const error = ref("")



// FUNCIÓN
function agregarProducto(){

if(producto.value === "" || cantidad.value === "" || precio.value === ""){
error.value = "Todos los campos son obligatorios"
return
}

error.value = ""

// AGREGAR PRODUCTO
pedidos.value.push({
  producto: producto.value,
  cantidad: cantidad.value,
  precio: precio.value
})

// CALCULAR TOTAL
total.value += cantidad.value * precio.value

// LIMPIAR CAMPOS
producto.value = ""
cantidad.value = ""
precio.value = ""

}
</script>

<template>

<div class="container">

<h1>Registro de Pedidos</h1>

<input type="text" placeholder="Producto" v-model="producto">

<input type="number" placeholder="Cantidad" v-model="cantidad">

<input type="number" placeholder="Precio" v-model="precio">

<br><br>

<button @click="agregarProducto">
Agregar Producto
</button>

<p class="error" v-if="error">{{ error }}</p>

<h2>Lista de productos</h2>

<ul>
<li v-for="item in pedidos" :key="item.producto">
{{ item.producto }} - Cantidad: {{ item.cantidad }} - ${{ item.precio }}
</li>
</ul>

<h2>Total: ${{ total }}</h2>

</div>

</template>

<style scoped>

.container{
max-width:400px;
margin:auto;
padding:20px;
font-family:Arial;
}

input{
margin:5px;
padding:6px;
}

button{
padding:8px;
}

.error{
color:red;
}

</style>