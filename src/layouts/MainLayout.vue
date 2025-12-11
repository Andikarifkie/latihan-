<template>
  <q-layout view="lHh Lpr lFf">
    <q-header elevated>
      <q-toolbar>
        <q-btn
          flat
          dense
          round
          icon="menu"
          aria-label="Menu"
          @click="toggleLeftDrawer"
        />

        <q-toolbar-title>
          Quasar App
        </q-toolbar-title>

        <div>Quasar v{{ $q.version }}</div>
      </q-toolbar>
    </q-header>

    <q-drawer v-model="leftDrawerOpen" show-if-above bordered>
        <q-item-label header> Main Menu</q-item-label>
      <q-list>
        <q-item clickable :to="{name: 'dashboardAdmin'}">
    <q-item-section
    avatar
    >
      <q-icon name="dashboard"/>
    </q-item-section>


    <q-item-section>
      <q-item-label>dashboard</q-item-label>
    </q-item-section>
  </q-item>

  <!-- ini disini -->
  <q-item clickable :to="{name: 'genreAdmin'}">
    <q-item-section
    avatar
    >
      <q-icon name="music_note "/>
    </q-item-section>

    <q-item-section>
      <q-item-label>Data Genre</q-item-label>
    </q-item-section>
  </q-item>

  <!-- lanjur hari ini -->
  <q-item clickable :to="{name: 'movieAdmin'}">
    <q-item-section
    avatar
    >
      <q-icon name="movie"/>
    </q-item-section>

    <q-item-section>
      <q-item-label>Data Movie</q-item-label>
    </q-item-section>
  </q-item>
  <!-- sampe disini -->

      </q-list>
    </q-drawer>

    <q-page-container>
      <router-view />
    </q-page-container>
    <q-footer elevated class="bg-accent text-black text-center">
      <div class="q-pa-sm">© 2025 Movie App by Andika</div>
    </q-footer>
  </q-layout>
</template>

<script setup>
import { ref } from 'vue'

const leftDrawerOpen = ref(false)

function toggleLeftDrawer () {
  leftDrawerOpen.value = !leftDrawerOpen.value
}
</script>
