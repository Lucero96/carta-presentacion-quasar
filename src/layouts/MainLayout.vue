<template>
  <q-layout view="lHh Lpr lFf">
    <!-- ======== HEADER ======== -->
    <q-header class="glass-header q-px-xl q-py-md fixed-top">
      <q-toolbar class="row items-center justify-between">
        <!-- Logo / Nombre -->
        <div class="text-h6 text-bold text-white">
          Lucero<span class="text-primary">Ayala</span>
        </div>

        <!-- Menú de navegación -->
        <div class="row items-center q-gutter-md text-white text-weight-medium">
          <q-btn flat label="INICIO" @click="scrollTo('inicio')" class="nav-btn" />
          <q-btn flat label="SOBRE MÍ" @click="scrollTo('sobre-mi')" class="nav-btn" />
          <q-btn flat label="TECH STACK" @click="scrollTo('tech-stack')" class="nav-btn" />
          <q-btn flat label="PROYECTOS" @click="scrollTo('proyectos')" class="nav-btn" />
          <q-btn flat label="CONTACTO" @click="scrollTo('contacto')" class="nav-btn" />
        </div>
      </q-toolbar>
    </q-header>

    <!-- ======== CONTENIDO PRINCIPAL ======== -->
    <q-page-container>
      <router-view />
    </q-page-container>

    <!-- ======== FOOTER (opcional) ======== -->
    <q-footer class="footer text-center text-white q-py-sm">
      <div>© {{ new Date().getFullYear() }} Lucero Ayala — Desarrolladora Web 💜</div>
    </q-footer>
  </q-layout>
</template>

<script setup>
const scrollTo = (id) => {
  const section = document.getElementById(id)
  if (section) section.scrollIntoView({ behavior: 'smooth' })
}
</script>

<style scoped>
/* ======== HEADER GLASS ======== */
.glass-header {
  background: rgba(15, 15, 35, 0.75);
  backdrop-filter: blur(10px);
  border-bottom: 1px solid rgba(255, 255, 255, 0.08);
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.4);
  transition: background 0.3s ease;
}

/* ======== BOTONES DEL NAV ======== */
.nav-btn {
  color: #f8f8f8;
  font-size: 1rem;
  letter-spacing: 0.5px;
  text-transform: uppercase;
  transition:
    color 0.3s,
    transform 0.2s;
}

.nav-btn:hover {
  color: #b388ff;
  transform: translateY(-2px);
}

/* ======== FOOTER ======== */
.footer {
  background: rgba(10, 10, 25, 0.85);
  border-top: 1px solid rgba(255, 255, 255, 0.05);
  font-size: 0.9rem;
}

/* ======== EFECTO FIJO ======== */
.fixed-top {
  position: fixed;
  top: 0;
  width: 100%;
  z-index: 999;
}
</style>
