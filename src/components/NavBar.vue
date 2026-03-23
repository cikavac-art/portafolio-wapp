<template>
    <main>
        <nav class="navbar fixed-top navbar-dark bg-vintage-grape flex-nowrap">
            <div class="container-fluid">
                <RouterLink class="routerLink" :to="{ name: 'home' }"><a class="navbar-brand" href="#"><i class="bi bi-moon-stars"></i>TempApp</a></RouterLink>
                <div>
                    <ul class="navbar-nav mb-2 d-flex flex-row gap-2">
                        <li class="nav-item">
                            <button type="button" class="btn btn-outline-frosted-mint btn-animated" @click="toggleModal"><i class="bi bi-info-circle-fill"></i></button>
                        </li>
                        <li class="nav-item">
                            <button type="button" class="btn btn-outline-frosted-mint btn-animated"><i class="bi bi-plus"></i></button>
                        </li>
                    </ul>

                    <BaseModal :modalActive="modalActive" @close-modal="toggleModal">
                    <h4>TempApp le permite buscar el tiempo en su localidad</h4>
                    <hr>
                    <h5>Modo de uso:</h5>
                    <p>Busca tu ciudad ingresandola en el buscador. Esto creará una card con la información actual del tiempo para tu busqueda</p>
                    <p>Presione el ícono "+" si desea guardar la localidad elegida para verla en otro momento.</p>
                    <p>Para eliminar una card de su lista, utilice el boton de eliminar que se encuentra en la esquina superior derecha de cada card</p>
                    </BaseModal>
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
import BaseModal from './BaseModal.vue';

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

const modalActive = ref(null);
const toggleModal = () => {
    modalActive.value = !modalActive.value;
};
</script>