<template>
    <main>
        <nav class="navbar fixed-top navbar-dark bg-vintage-grape flex-nowrap">
            <div class="container-fluid">
                <RouterLink class="routerLink" :to="{ name: 'home' }"><a class="navbar-brand" href="#"><i class="bi bi-moon-stars"></i>TempApp</a></RouterLink>
                <div>
                    <ul class="navbar-nav mb-2">
                        <li class="nav-item">
                            <button type="button" class="btn btn-outline-frosted-mint btn-animated"><i class="bi bi-info-circle-fill"></i></button>
                        </li>
                    </ul>
                </div>
                <div class="container-fluid justify-content-center d-inline-flex text-white">
                    <span class="d-none d-lg-block">{{ fechaActualLarga }}</span>
                    <span class="d-lg-none">{{ fechaActualCorta }}</span>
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
import { RouterLink } from 'vue-router'; 

    const fechaActualLarga = ref(new Date().toLocaleDateString('es-ES', {
        weekday: 'long', // Opcional: muestra "lunes", "martes", etc.
        year: 'numeric',
        month: 'long',
        day: 'numeric'
    }));

    const fechaActualCorta = ref(new Date().toLocaleDateString('es-ES', {
        day: 'numeric',
        month: 'numeric',
        year: 'numeric'
    }));
</script>