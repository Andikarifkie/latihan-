<template>
<!-- inside vue code -->
  <q-page class="flex flex-center">
    <!-- {{ nama }} -->
    <q-input
    v-model="nama"
    outlined
    label="Masukan Nama"
    />
  </q-page>
</template>

<script setup>
// outside vue code
import  { ref } from "vue"

const nama = ref('')
</script>
