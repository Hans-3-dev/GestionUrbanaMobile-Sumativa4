
<template>
  <ion-page>
    <ion-header>
      <ion-toolbar>
        <ion-title>Gestión Urbana</ion-title>
      </ion-toolbar>
    </ion-header>

    <ion-content>
      <section class="bienvenida">
        <h1>Encuentra tu próxima propiedad</h1>
        <p>Explora nuestras opciones de arriendo.</p>
      </section>

      <main class="contenedor">
        <h2>Propiedades disponibles</h2>
        <p class="aviso">
          Catálogo de propiedades consultado desde Django.
        </p>

        <div class="rejilla">
          <ion-card
            v-for="propiedad in propiedades"
            :key="propiedad.id"
          >
            <div class="imagen">
              {{ propiedad.icono }}
            </div>

            <ion-card-header>
              <ion-card-title>
                {{ propiedad.titulo }}
              </ion-card-title>
              <p class="direccion">
                {{ propiedad.direccion }}
              </p>
            </ion-card-header>

            <ion-card-content>
              <p>
                {{ propiedad.dormitorios }} dormitorios ·
                {{ propiedad.banos }} baños ·
                {{ propiedad.superficie }} m²
              </p>

              <h3 class="precio">
                ${{ propiedad.precio.toLocaleString('es-CL') }}
                / mes
              </h3>

              <ion-badge color="success">
                Disponible
              </ion-badge>
            </ion-card-content>
          </ion-card>
        </div>
      </main>
    </ion-content>
  </ion-page>
</template>


<script setup lang="ts">
import { ref, onMounted } from 'vue';

import {
  IonPage,
  IonHeader,
  IonToolbar,
  IonTitle,
  IonContent,
  IonCard,
  IonCardHeader,
  IonCardTitle,
  IonCardContent,
  IonBadge
} from '@ionic/vue';

interface PropiedadAPI {
  id: number;
  tipo: string;
  direccion: string;
  comuna: string;
  superficie: number;
  dormitorios: number;
  banos: number;
  valor_arriendo: number;
  estado: string;
}

interface PropiedadTarjeta {
  id: number;
  titulo: string;
  direccion: string;
  dormitorios: number;
  banos: number;
  superficie: number;
  precio: number;
  icono: string;
}

const propiedades = ref<PropiedadTarjeta[]>([]);

onMounted(async () => {
  try {
    const respuesta = await fetch(
      'https://gestion-urbana-django-s4.onrender.com/api/propiedades/'
    );

    if (!respuesta.ok) {
      throw new Error('No fue posible consultar las propiedades');
    }

    const datos: { propiedades: PropiedadAPI[] } =
      await respuesta.json();

    propiedades.value = datos.propiedades.map((p) => ({
      id: p.id,
      titulo: `${p.tipo} en ${p.comuna}`,
      direccion: p.direccion,
      dormitorios: p.dormitorios,
      banos: p.banos,
      superficie: p.superficie,
      precio: p.valor_arriendo,
      icono:
        p.tipo === 'Casa' ? '🏡' :
        p.tipo === 'Oficina' ? '🏬' :
        '🏢'
    }));

  } catch (error) {
    console.error('Error al conectar con Django:', error);
  }
});
</script>


<style scoped>
ion-toolbar {
  --background: #173b61;
  --color: white;
}

ion-content {
  --background: #f0f4f8;
}

.bienvenida {
  background: linear-gradient(135deg, #19456e, #2876ad);
  color: white;
  padding: 32px 22px;
  text-align: center;
}

.bienvenida h1 {
  font-size: 25px;
  font-weight: bold;
  margin-bottom: 10px;
}

.bienvenida p {
  font-size: 14px;
}

.contenedor {
  max-width: 1050px;
  margin: auto;
  padding: 18px 12px;
}

.contenedor h2 {
  font-size: 21px;
  color: #173b61;
}

.aviso {
  color: #64748b;
  font-size: 12px;
}

.rejilla {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: 12px;
}

ion-card {
  --background: white;
  --color: #334155;
  margin: 8px 0;
  border-radius: 14px;
}

ion-card-title {
  color: #173b61;
  font-size: 19px;
}

.imagen {
  background: #d9e8f4;
  text-align: center;
  padding: 25px;
  font-size: 54px;
}

.direccion {
  font-size: 13px;
  color: #64748b;
}

.precio {
  color: #0877b9;
  font-size: 21px;
  font-weight: bold;
}
</style>
