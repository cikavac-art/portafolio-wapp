<template>
    <div v-for="city in savedCities" :key="city.id">
        <CityCard :city="city" @click="goToCityView(city)"/>
    </div>

    <p class="bg-lavender-grey text-ash-grey" v-if="savedCities.length === 0">
        No hay localidades guardadas. Para guardar una localidad, ingresala en el buscador de arriba.
    </p>
</template>

<script setup>
import { ref } from 'vue';
import axios from 'axios';
import CityCard from './CityCard.vue';
import { useRouter } from "vue-router";
const apiKey = import.meta.env.VITE_API_KEY;

const savedCities = ref([]);
const getCities = async () => { 
    if (localStorage.getItem('savedCities')) {
        savedCities.value = JSON.parse(localStorage.getItem('savedCities'));

        const requests = [];
        savedCities.value.forEach((city) => {
            requests.push(
                axios.get(`http://api.weatherapi.com/v1/forecast.json?key=${apiKey}&q=id:${city.id}&days=1&aqi=no&alerts=no&lang=es`)
            );
        });

        const weatherData = await Promise.all(requests);

        weatherData.forEach((value, index) => {
            savedCities.value[index].weather = value.data;
        })
    };
};

await getCities();

const router = useRouter();
const goToCityView = (city) => { 
    router.push({
        name: 'cityView',
        params: { country: city.country, city: city.city },
        query: {id: city.id},
    });
};

</script>

<style lang="scss" scoped>

</style>