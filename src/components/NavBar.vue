<template>
    <main>
        <nav class="navbar fixed-top navbar-expand-lg navbar-dark bg-vintage-grape">
            <div class="container-fluid">
                <a class="navbar-brand" href="#"><i class="bi bi-moon-stars"></i>TempApp</a>
                <div class="container-fluid justify-content-center d-inline-flex text-white">
                {{ fechaActual }}
                </div>
            </div>
            <div class="d-flex ms-auto">
                <!--RELOJ-->
                <Reloj />
            </div>
        </nav>
    </main>
</template>


<script setup>
import { ref } from 'vue';
import Reloj from './Reloj.vue';   

    const fechaActual = ref(new Date().toLocaleDateString('es-ES', {
        weekday: 'long', // Opcional: muestra "lunes", "martes", etc.
        year: 'numeric',
        month: 'long',
        day: 'numeric'
    }));
</script>