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
                            <button type="button" class="btn btn-outline-frosted-mint btn-animated" @click="addCity" v-if="route.query.preview"><i class="bi bi-plus"></i></button>
                        </li>
                    </ul>

                    <BaseModal :modalActive="modalActive" @close-modal="toggleModal">
                    <h4>TempApp le permite buscar el tiempo en su localidad</h4>
                    <hr>
                    <h5>Modo de uso:</h5>
                    <p>Busca tu ciudad ingresandola en el buscador. Esto creará una card con la información actual del tiempo para tu busqueda</p>
                    <p>Presione el ícono "+" si desea guardar la localidad elegida para verla en otro momento.</p>
                    <p>Para eliminar una card de su lista, utilice el boton de <i class="bi bi-trash3-fill"></i> Borrar que se encuentra al final de cada card</p>
                    <p>Para volver al menú Home, haga click en TempApp</p>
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
import { RouterLink, useRouter, useRoute } from 'vue-router'; 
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

const savedCities = ref([]);
const route = useRoute();
const router = useRouter();
const addCity = () => {
    if (localStorage.getItem('savedCities')) {
        savedCities.value = JSON.parse(localStorage.getItem('savedCities'))
    };

    const locationObj = {
        id: route.query.id,
        country: route.params.country,
        city: route.params.city,
    };

    savedCities.value.push(locationObj);
    localStorage.setItem('savedCities', JSON.stringify(savedCities.value));

    let query = Object.assign({}, route.query);
    delete query.preview;
    query.id = locationObj.id;
    router.replace({ query });
 };

const modalActive = ref(null);
const toggleModal = () => {
    modalActive.value = !modalActive.value;
};
</script>