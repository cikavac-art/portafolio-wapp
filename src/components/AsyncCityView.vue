<template>
    <div class="d-flex flex-column justify-content-center">
        <!--BANNER-->
        <div v-if="route.query.preview" class="text-frosted-mint p-1 bg-lavender-grey text-center">
            <p>Actualmente estás previsualizando esta ciudad, presiona el botón "+" para añadirla a tu lista.</p>
        </div>
        <!--WEATHER OVERVIEW-->
        <div class="weather-overview container">
            <div class="row text-frosted-mint justify-content-center">
                <div class="col-md-4 p-3 rounded-3 me-4 bg-coffee-bean">
                    <h3>{{ route.params.city }}</h3>
                    <p> {{ route.query.region }}, {{ route.params.country }}</p>
                    <img v-if="weatherData?.current?.condition?.icon" :src="weatherData.current.condition.icon" :alt="icon" class="current-icon ">
                </div>
                <div class="col-md-6 p-3 bg-coffee-bean rounded-3">
                    <h5>Hora a Hora</h5>
                </div>
                <div>
                    <h5>Pronóstico Semanal</h5>
                </div>
                <div>

                </div>

            </div>

        </div>
        
    </div>
</template>

<script setup>
import axios from 'axios';
import { useRoute } from 'vue-router';
import { ref } from 'vue';
const apiKey = import.meta.env.VITE_API_KEY;

const route = useRoute();
const weatherData = ref(null);

const getWeatherData = async () => {
    try {
        const response = await axios.get(`https://api.weatherapi.com/v1/forecast.json?key=${apiKey}&q=id:${route.query.id}&days=10&aqi=no&alerts=no`);

        // Extract data from weatherapi.com response
        weatherData.value = {
            current: response.data.current,
            forecast: response.data.forecast,
            daily: response.data.forecast.forecastday,
            hourly: [],
            location: response.data.location,
            timezone_offset: response.data.location.tz_id
        };

        // Flatten hourly data from all days into a single array
        response.data.forecast.forecastday.forEach((day) => {
            if (day.hour) {
                weatherData.value.hourly.push(...day.hour);
            }
        });

        console.log('Weather Data loaded:', weatherData.value);
    } catch (err) {
        console.error('Error fetching weather data:', err.response?.data || err.message);
    }
};

getWeatherData();
</script>

<style lang="scss" scoped>


</style>