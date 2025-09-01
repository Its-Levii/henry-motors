<template>
    <div>
        <main class="banner">
            <video class="banner" autoplay loop muted playsinline>
                <source :src="require('@/assets/bannervideo.mp4')" type="video/mp4">
        </video>
        <div class="banner-text">
            <h1>Bienvenido a <span>Henry Motors</span></h1>
            <p>Descubre la velocidad, el lujo y la innovación.</p>
            <a href="#carros" class="banner-btn">Explorar</a>
        </div>
        </main>
    </div>
</template>

<script>
export default {
  name: 'MiBanner',
}
</script>

<style>
.banner {
  position: relative;
  width: 100%;
  height: 100vh;
}

.banner video {
  width: 100%;
  height: 100%;
  object-fit: cover;
  filter: brightness(70%);
}

.banner-text {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  color: white;
  font-size: 3rem;
  font-weight: bold;
  text-align: center;
  text-shadow: 2px 2px 8px rgba(0, 0, 0, 0.8);
}

.banner-text h1 {
  font-size: 3.5rem;
  font-weight: bold;
  text-shadow: 2px 2px 10px rgba(0, 0, 0, 0.8);
}

.banner-text h1 span {
  color: #e63946;
}

.banner-text p {
  margin-top: 1rem;
  font-size: 1.2rem;
  color: #f1f1f1;
  text-shadow: 1px 1px 5px rgba(0, 0, 0, 0.6);
}

.banner-btn {
  display: inline-block;
  margin-top: 2rem;
  padding: 1rem 2.5rem;
  background: black;
  border-radius: 50px;
  color: #e63946;
  font-size: 1.3rem;
  font-weight: bold;
  text-decoration: none;
  cursor: pointer;
  transition: all 0.3s ease-in-out;
  box-shadow: 0 4px 12px rgba(0,0,0,0.6);
  letter-spacing: 1px;
}

.banner-btn:hover {
  background: #e63946;
  color: white;
  border-color: #e63946;
  transform: scale(1.08);
}

html {
  scroll-behavior: smooth;
}

</style>
