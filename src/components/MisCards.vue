<template>
        <div id="carros" class="carros">
            <div v-for="marca in marcas" :key="marca.codigo" class="card" @click="mostrarCarro(marca)">
                <div class="component-img">
                    <img :src="require(`@/assets/${marca.imagen}`)" :alt="marca.nombre" class="imagen-card">
                    <h4 class="name-card-float">{{ marca.nombre }}</h4>
                    <span v-if="marca.masVendido" class="sticker-mas-vendido">Más vendido</span>
                </div>
                <div class="component-detail">
                    <h3>{{ marca.precio }}</h3>
                    <p class="modelo-card">{{ marca.modelo }}</p>
                </div>
            </div>
        </div>
</template>

<script>
export default {
    name: 'MiCards',
    data() {
        return {
        marcas: [
          { codigo: "1", nombre: "Ferrari", imagen: "ferrari.jpg", modelo: "488 Spider", precio: "USD $280.000", masVendido: true, velMax: 330 },
          { codigo: "2", nombre: "Porsche", imagen: "porsche.jpg", modelo: "911 Turbo S", precio: "USD $200.000", masVendido: false, velMax: 320 },
          { codigo: "3", nombre: "Lamborghini", imagen: "lamborghini.jpg", modelo: "Aventador", precio: "USD $350.000", masVendido: false, velMax: 350 },
          { codigo: "4", nombre: "Bugatti", imagen: "bugatti.jpg", modelo: "Veyron", precio: "USD $1.500.000", masVendido: false, velMax: 408 },
          { codigo: "5", nombre: "McLaren", imagen: "mclaren.jpg", modelo: "720S", precio: "USD $310.000", masVendido: false, velMax: 341 },
          { codigo: "6", nombre: "BMW", imagen: "bmw.jpg", modelo: "M4 Competition", precio: "USD $120.000", masVendido: false, velMax: 290 },
          { codigo: "7", nombre: "Mercedes-Benz", imagen: "mercedes.jpg", modelo: "AMG GT", precio: "USD $150.000", masVendido: false, velMax: 304 },
          { codigo: "8", nombre: "Audi", imagen: "audi.jpg", modelo: "R8 V10", precio: "USD $180.000", masVendido: false, velMax: 330 },
          { codigo: "9", nombre: "Aston Martin", imagen: "astonmartin.jpg", modelo: "DB11", precio: "USD $220.000", masVendido: false, velMax: 322 },
          { codigo: "10", nombre: "Maserati", imagen: "maserati.jpg", modelo: "GranTurismo", precio: "USD $160.000", masVendido: false, velMax: 300 },
          { codigo: "11", nombre: "Lexus", imagen: "lexus.jpg", modelo: "LC 500", precio: "USD $100.000", masVendido: false, velMax: 270 },
          { codigo: "12", nombre: "Ford", imagen: "ford.jpg", modelo: "GT", precio: "USD $500.000", masVendido: false, velMax: 348 }
]

        }
    },

    methods: {
  mostrarCarro(carro) {
    let mensaje = `${carro.nombre} ${carro.modelo}\nVelocidad máxima: ${carro.velMax} km/h`;
    if (carro.masVendido) {
      mensaje += "\n¡Este es nuestro más vendido!";
    }
    alert(mensaje);
  }
},
    
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;

  font-family: "Open Sans", sans-serif;
  font-optical-sizing: auto;
  font-style: normal;
}

.carros {
  width: 90%;
  display: grid;
  margin: 2rem auto;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 2rem;
  padding: 1rem;
}

.card {
  background-color: #111;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 4px 12px rgba(0,0,0,0.8);
  transition: all 0.3s ease-in-out;
  border: 2px solid transparent;
}

.card:hover {
  transform: translateY(-8px);
  border-color: #e63946;
  box-shadow: 0 8px 20px rgba(230, 57, 70, 0.6);
  cursor: pointer;
}

.component-img {
  position: relative;
  width: 100%;
  height: 200px;
  overflow: hidden;
}

.imagen-card {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.5s ease;
}

.card:hover .imagen-card {
  transform: scale(1.08);
}

.name-card-float {
  position: absolute;
  bottom: 10px;
  left: 15px;
  padding: 0.5rem 1rem;
  background: rgba(0, 0, 0, 0.7);
  color: white;
  font-weight: bold;
  font-size: 1.2rem;
  border-radius: 20px;
  text-transform: uppercase;
}

.component-detail {
  padding: 1rem;
  text-align: center;
}

.sticker-mas-vendido {
  position: absolute;
  top: 10px;
  right: 10px;
  background-color: #e63946;
  color: white;
  font-weight: bold;
  padding: 0.4rem 0.8rem;
  border-radius: 12px;
  font-size: 0.9rem;
  text-transform: uppercase;
  box-shadow: 0 2px 6px rgba(0,0,0,0.5);
}

.component-detail h3 {
  color: #e63946;
  font-size: 1.5rem;
  margin-bottom: 0.5rem;
}

.modelo-card {
  font-size: 1.1rem;
  color: #f1f1f1;
  font-weight: 500;
}
</style>
