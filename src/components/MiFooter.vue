<template>
  <footer class="footer">
    <div class="footer-content">
      <h2><span>Henry</span> Motors</h2>
      <p>© 2025 Henry Motors. Todos los derechos reservados.</p>
      <div class="footer-links">
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#services">Services</a>
        <a href="#carros">Catálogo</a>
      </div>
    </div>
  </footer>
</template>

<script>
export default {
  name: "MiFooter"
}
</script>

<style>
.footer {
  background-color: #000;
  color: #e63946;
  text-align: center;
  padding: 2rem 1rem;
  margin-top: 3rem;
  box-shadow: 0 -3px 10px rgba(0,0,0,0.7);
}

.footer-content h2 {
  font-size: 2rem;
  margin-bottom: 0.5rem;
}

.footer-content h2 span {
  color: white;
}

.footer-content p {
  margin: 0.5rem 0 1.5rem 0;
  font-size: 0.9rem;
  color: #ccc;
}

.footer-links {
  display: flex;
  justify-content: center;
  gap: 2rem;
  flex-wrap: wrap;
}

.footer-links a {
  color: #e63946;
  text-decoration: none;
  font-weight: bold;
  transition: color 0.3s;
}

.footer-links a:hover {
  color: white;
}
</style>