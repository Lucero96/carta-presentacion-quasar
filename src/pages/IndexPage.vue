<template>
  <q-page class="portfolio-page">
    <!-- HEADER -->
    <q-header elevated class="navbar">
      <q-toolbar>
        <div class="text-h6 logo">Lucero<span class="text-accent">Ayala</span></div>
        <q-space />
        <q-btn flat dense label="INICIO" @click="scrollTo('inicio')" />
        <q-btn flat dense label="SOBRE MÍ" @click="scrollTo('sobre-mi')" />
        <q-btn flat dense label="TECH STACK" @click="scrollTo('tecnologias')" />
        <q-btn flat dense label="PROYECTOS" @click="scrollTo('proyectos')" />
        <q-btn flat dense label="CONTACTO" @click="scrollTo('contacto')" />
      </q-toolbar>
    </q-header>

    <!-- HERO -->
    <section id="inicio" class="hero-section row items-center justify-around q-pa-lg">
      <div class="col-12 col-md-6 q-pa-lg">
        <div class="text-h3 text-bold text-gradient q-mb-sm">Hola, soy Lucero Ayala</div>
        <div class="text-subtitle1 text-grey-2 q-mb-md">
          Desarrolladora Web & Apasionada por la Tecnología 💻
        </div>
        <p class="q-mb-md text-grey-4" style="max-width: 600px">
          Combino diseño, programación y creatividad para crear experiencias digitales funcionales y
          con propósito. Me apasiona la Inteligencia Artificial, el desarrollo full-stack y el
          diseño centrado en el usuario.
        </p>
        <q-btn
          class="btn-gradient q-mr-md"
          glossy
          label="Ver Proyectos"
          icon-right="arrow_forward"
          @click="scrollTo('proyectos')"
        />
      </div>

      <!-- Imagen flotante -->
      <div class="col-12 col-md-5 flex flex-center">
        <div class="layla-frame">
          <img src="~assets/linda.jpeg" alt="Lucero Ayala" class="layla-img" />
          <div class="light-orb orb1"></div>
          <div class="light-orb orb2"></div>
          <div class="light-orb orb3"></div>
        </div>
      </div>
    </section>

    <!-- SOBRE MÍ -->
    <section id="sobre-mi" class="section text-center q-mt-xl">
      <div class="text-h4 text-bold text-gradient q-mb-md">Sobre mí</div>
      <p class="text-grey-4 q-mx-auto" style="max-width: 700px; font-size: 1.1rem">
        Soy estudiante de Ingeniería de la Información y Sistemas en la Universidad ESAN. Me encanta
        desarrollar interfaces modernas, intuitivas y funcionales. Busco combinar tecnología y
        creatividad para impactar positivamente en la sociedad.
      </p>
    </section>

    <!-- TECH STACK -->
    <section id="tecnologias" class="section tech text-center q-mt-xl">
      <div class="text-h4 text-bold text-gradient q-mb-lg">Tech Stack 💡</div>

      <q-carousel
        v-model="techSlide"
        navigation
        infinite
        animated
        autoplay
        height="240px"
        arrows
        transition-prev="slide-right"
        transition-next="slide-left"
        class="bg-transparent"
      >
        <q-carousel-slide
          v-for="(group, index) in techGroups"
          :name="index"
          :key="index"
          class="q-pa-md"
        >
          <div class="row justify-center q-col-gutter-lg">
            <q-card
              v-for="(tech, i) in group"
              :key="i"
              class="col-xs-6 col-sm-3 col-md-2 bg-glass text-center q-pa-md tech-card"
            >
              <q-img
                :src="tech.logo"
                :alt="tech.name"
                fit="contain"
                style="width: 70px; height: 70px; margin: auto"
              />
              <div class="text-subtitle2 q-mt-sm text-white text-weight-bold">{{ tech.name }}</div>
            </q-card>
          </div>
        </q-carousel-slide>
      </q-carousel>
    </section>

    <!-- PROYECTOS -->
    <section id="proyectos" class="section projects text-center q-mt-xl">
      <div class="text-h4 text-bold text-gradient q-mb-lg">Proyectos Destacados 🚀</div>

      <div class="row justify-center q-gutter-lg q-pa-md">
        <q-card
          v-for="(project, i) in projects"
          :key="i"
          class="col-xs-12 col-sm-5 col-md-3 project-card bg-glass"
          flat
          bordered
        >
          <q-img :src="project.image" :alt="project.title" class="project-img" ratio="16/9" />
          <q-card-section>
            <div class="text-h6 text-bold text-white">{{ project.title }}</div>
            <div class="text-caption text-grey-5 q-mt-sm">{{ project.description }}</div>
          </q-card-section>

          <q-separator dark />

          <q-card-actions align="around">
            <q-btn
              flat
              color="accent"
              icon="visibility"
              label="Demo"
              :href="project.demoLink"
              target="_blank"
            />
            <q-btn
              flat
              color="accent"
              icon="code"
              label="GitHub"
              :href="project.github"
              target="_blank"
            />
          </q-card-actions>
        </q-card>
      </div>
    </section>

    <!-- CONTACTO -->
    <section id="contacto" class="section contact text-center q-mt-xl q-py-xl">
      <div class="text-h4 text-bold text-gradient q-mb-md">Contáctame 💌</div>
      <p class="text-grey-4 q-mb-lg">¿Tienes una idea o colaboración? ¡Hablemos!</p>
      <q-btn
        color="accent"
        glossy
        icon="email"
        label="Enviar mensaje"
        href="mailto:lucero.ayala@uesan.edu.pe"
        size="lg"
      />
    </section>

    <!-- FONDO -->
    <div class="floating-shapes">
      <div class="shape s1"></div>
      <div class="shape s2"></div>
      <div class="shape s3"></div>
    </div>
  </q-page>
</template>

<script setup>
import { ref } from 'vue'

const techSlide = ref(0)
const techs = [
  {
    name: 'HTML5',
    logo: 'https://cdn.jsdelivr.net/gh/devicons/devicon/icons/html5/html5-original.svg',
  },
  {
    name: 'CSS3',
    logo: 'https://cdn.jsdelivr.net/gh/devicons/devicon/icons/css3/css3-original.svg',
  },
  {
    name: 'JavaScript',
    logo: 'https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg',
  },
  {
    name: 'Vue.js',
    logo: 'https://cdn.jsdelivr.net/gh/devicons/devicon/icons/vuejs/vuejs-original.svg',
  },
  {
    name: 'Firebase',
    logo: 'https://cdn.jsdelivr.net/gh/devicons/devicon/icons/firebase/firebase-plain.svg',
  },
  {
    name: 'Python',
    logo: 'https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg',
  },
  {
    name: 'GitHub',
    logo: 'https://cdn.jsdelivr.net/gh/devicons/devicon/icons/github/github-original.svg',
  },
  {
    name: 'Flutter',
    logo: 'https://cdn.jsdelivr.net/gh/devicons/devicon/icons/flutter/flutter-original.svg',
  },
]
const techGroups = []
for (let i = 0; i < techs.length; i += 4) {
  techGroups.push(techs.slice(i, i + 4))
}

const projects = [
  {
    title: 'GreenLoop',
    description: 'Sistema de reciclaje inteligente con IA.',
    image: new URL('../assets/greenloop.png', import.meta.url).href,
  },
  {
    title: 'Jake-Prime',
    description: 'Robot educativo modular con visión IA.',
    image: new URL('../assets/jakeprime.png', import.meta.url).href,
  },
  {
    title: 'Farma Unidas',
    description: 'Tienda virtual FlutterFlow para boticas.',
    image: new URL('../assets/farmaunidas.png', import.meta.url).href,
  },
]

function scrollTo(id) {
  const el = document.getElementById(id)
  if (el) el.scrollIntoView({ behavior: 'smooth' })
}
</script>

<style scoped>
/* === FONDO PRINCIPAL === */
.portfolio-page {
  background: radial-gradient(circle at 40% 40%, #181b3a 0%, #090a1c 80%);
  color: white;
  overflow-x: hidden;
}

/* === HEADER (mejorado) === */
.navbar {
  background: linear-gradient(180deg, rgba(10, 10, 25, 0.95) 0%, rgba(20, 20, 45, 0.85) 100%);
  backdrop-filter: blur(10px);
  border-bottom: 1px solid rgba(255, 255, 255, 0.1);
  box-shadow: 0 4px 20px rgba(198, 162, 255, 0.3);
  padding: 15px 70px;
  height: 80px;
  display: flex;
  align-items: center;
}

.logo {
  font-weight: 800;
  font-size: 1.4rem;
  letter-spacing: 0.5px;
}

.text-accent {
  color: #c58aff;
}

.q-toolbar {
  min-height: 60px;
}

.q-btn {
  color: white;
  font-weight: 600;
  font-size: 0.95rem;
  margin: 0 15px;
  transition:
    color 0.3s,
    transform 0.2s;
}

.q-btn:hover {
  color: #c58aff;
  transform: translateY(-2px);
}

/* === HERO === */
.hero-section {
  padding-top: 130px;
  padding-bottom: 100px;
}
.text-gradient {
  background: linear-gradient(90deg, #c6a2ff, #6ea3ff);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}
.btn-gradient {
  background: linear-gradient(90deg, #6ea3ff, #c6a2ff);
  color: white;
  border-radius: 10px;
  transition: 0.3s;
}
.btn-gradient:hover {
  transform: scale(1.05);
  box-shadow: 0 0 20px rgba(198, 162, 255, 0.5);
}

/* === IMAGEN === */
.layla-frame {
  position: relative;
  width: 330px;
  height: 330px;
  border-radius: 50%;
  overflow: hidden;
  box-shadow: 0 0 40px rgba(198, 162, 255, 0.3);
  animation: float 6s ease-in-out infinite;
}
.layla-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  border-radius: 50%;
}
.light-orb {
  position: absolute;
  border-radius: 50%;
  background: radial-gradient(circle, rgba(198, 162, 255, 0.4), transparent 70%);
  animation: pulse 5s infinite ease-in-out;
}
.orb1 {
  width: 150px;
  height: 150px;
  top: -40px;
  left: -40px;
  animation-delay: 0s;
}
.orb2 {
  width: 100px;
  height: 100px;
  bottom: 20px;
  right: -20px;
  animation-delay: 1.5s;
}
.orb3 {
  width: 80px;
  height: 80px;
  top: 60%;
  left: 70%;
  animation-delay: 2.5s;
}

/* === TARJETAS Y CARRUSEL === */
.bg-glass {
  background-color: rgba(255, 255, 255, 0.05);
  border: 1px solid rgba(255, 255, 255, 0.08);
  border-radius: 12px;
  transition: 0.3s;
}
.tech-card:hover {
  transform: translateY(-10px);
  box-shadow: 0 0 25px rgba(198, 162, 255, 0.4);
}
.project-card:hover {
  transform: scale(1.03);
  box-shadow: 0 0 25px rgba(198, 162, 255, 0.4);
}

/* === ANIMACIONES === */
@keyframes float {
  0%,
  100% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-10px);
  }
}
@keyframes pulse {
  0%,
  100% {
    opacity: 0.5;
    transform: scale(1);
  }
  50% {
    opacity: 1;
    transform: scale(1.2);
  }
}
</style>
