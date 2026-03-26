<template>
    <div class="d-flex flex-column justify-content-center">
        <!--BANNER-->
        <div v-if="route.query.preview" class="text-frosted-mint p-1 bg-lavender-grey text-center">
            <p>Actualmente estás previsualizando esta ciudad, presiona el botón "+" para añadirla a tu lista.</p>
        </div>
        <!--WEATHER CARD-->
        <div class="weather-overview weather container bg-coffee-bean text-frosted-mint rounded-3">
            <div class="weather__body text-center mt-2">
                <h1 class="weather__city">{{ route.params.city }}</h1>
                <p class="text-lavender-grey">{{ weatherData.data.location.region }}, {{ route.params.country }}</p>
                <p class="weather__horalocal text-ash-grey">
                    {{ new Date(weatherData.data.location.localtime_epoch * 1000).toLocaleDateString('es-ES', {
                        weekday: "short",
                        day: "2-digit",
                        month: "long",
                    }) }}
                    {{ new Date(weatherData.data.location.localtime_epoch * 1000).toLocaleTimeString('es-ES', {
                        timeStyle: "short"
                    }) }}
                </p>
                <div class="weather__forecast bg-vintage-grape d-inline-block rounded-pill">
                    {{ weatherData.data.current.condition.text }}
                </div>
                <div class="d-flex justify-content-center">
                    <h1 class="mt-3 weather__temp">{{ Math.round(weatherData.data.current.temp_c) }}&deg;</h1>
                    <img :src="iconMap[weatherData.data.current.condition.code]" alt="weather icon"
                        class="weather__icon mt-3 ms-3">
                </div>
                <div class="weather__minmax d-flex justify-content-center text-lavender-grey">
                    <p>Min: {{ weatherData.data.forecast.forecastday[0].day.mintemp_c }}</p>
                    <p>Max: {{ weatherData.data.forecast.forecastday[0].day.maxtemp_c }}</p>
                </div>

            </div>
            <div class="weather__info">
                <div class="weather__card">
                    <i class="bi bi-thermometer-sun"></i>
                    <p>Sensación Térmica</p>
                    <p>{{ weatherData.data.current.feelslike_c }} °C</p>
                </div>
                <div class="weather__card">
                    <i class="bi bi-moisture"></i>
                    <p>Humedad</p>
                    <p>{{ weatherData.data.current.humidity }} %</p>
                </div>
                <div class="weather__card">
                    <i class="bi bi-wind"></i>
                    <p>Viento</p>
                    <p>{{ weatherData.data.current.wind_kph }} kph</p>
                </div>
                <div class="weather__card">
                    <i class="bi bi-speedometer"></i>
                    <p>Presión</p>
                    <p>{{ weatherData.data.current.pressure_mb }} hPa</p>
                </div>

            </div>
            <!--Hourly Weather-->
            <div class="mx-3 mt-5 text-ash-grey ">
                <div class="weather__hourly d-flex gap-3 overflow-x-scroll">
                    <div v-for="hour in weatherData.data.forecast.forecastday[0].hour" :key="hour.time"
                        class="weather__hour-card p-2 rounded-3 mb-3">
                        <p>{{ formatHourWithAMPM(hour.time) }}</p>
                        <img :src="iconMap[hour.condition.code]" :alt="hour.condition.text" class="weather__hour-icon">
                        <p>{{ Math.round(hour.temp_c) }}°C</p>
                    </div>
                </div>
            </div>
            <!--Weekly Weather-->
            <div class="mx-3 mt-5 text-coffee-bean">
                <div class="weather__weekly d-flex gap-3 justify-content-evenly overflow-x-scroll">
                    <div v-for="day in weatherData.data.forecast.forecastday" :key="day.date"
                        class="weather__day-card p-2 rounded-3 mb-3">
                        <p>{{ new Date(day.date).toLocaleDateString('es-ES', { weekday: 'short', day: '2-digit' }) }}
                        </p>
                        <img :src="iconMap[day.day.condition.code]" :alt="day.day.condition.text"
                            class="weather__hour-icon">
                        <p>{{ Math.round(day.day.maxtemp_c) }}° / {{ Math.round(day.day.mintemp_c) }}°</p>
                    </div>
                </div>
            </div>

            <div class="weather__delete d-inline-block justify-content-center gap-2 px-3 mt-3 text-ash-grey bg-lavender-grey rounded-pill"
                @click="removeCity">
                <i class="bi bi-trash3-fill"></i>
                <p>Borrar</p>
            </div>
        </div>
    </div>
</template>

<script setup>
import axios from 'axios';
import { useRoute, useRouter } from 'vue-router';
const apiKey = import.meta.env.VITE_API_KEY;

const route = useRoute();
const getWeatherData = async () => {
    try {
        const weatherData = await axios.get(`https://api.weatherapi.com/v1/forecast.json?key=${apiKey}&q=id:${route.query.id}&days=7&aqi=no&alerts=no&lang=es`);

        return weatherData;

    } catch (err) {
        console.log(err);
    }
};

const weatherData = await getWeatherData();
console.log(weatherData);

const router = useRouter();
const removeCity = () => {
    const cities = JSON.parse(localStorage.getItem("savedCities"));
    const updatedCities = cities.filter((city) => city.id !== route.query.id);

    localStorage.setItem("savedCities", JSON.stringify(updatedCities));
    router.push({
        name: "home",
    });
};



const formatHourWithAMPM = (timeString) => {
    const date = new Date(timeString);
    const hour = date.getHours();
    const displayHour = hour === 0 ? 12 : hour > 12 ? hour - 12 : hour;
    const period = hour >= 12 ? 'PM' : 'AM';
    return `${displayHour} ${period}`;
};

const iconMap = {
    1000: new URL('@/assets/img/113.svg', import.meta.url).href,
    1003: new URL('@/assets/img/116.svg', import.meta.url).href,
    1006: new URL('@/assets/img/119.svg', import.meta.url).href,
    1009: new URL('@/assets/img/122.svg', import.meta.url).href,
    1030: new URL('@/assets/img/143.svg', import.meta.url).href,
    1063: new URL('@/assets/img/176.svg', import.meta.url).href,
    1066: new URL('@/assets/img/179.svg', import.meta.url).href,
    1069: new URL('@/assets/img/182.svg', import.meta.url).href,
    1072: new URL('@/assets/img/185.svg', import.meta.url).href,
    1087: new URL('@/assets/img/200.svg', import.meta.url).href,
    1114: new URL('@/assets/img/227.svg', import.meta.url).href,
    1117: new URL('@/assets/img/230.svg', import.meta.url).href,
    1135: new URL('@/assets/img/248.svg', import.meta.url).href,
    1147: new URL('@/assets/img/260.svg', import.meta.url).href,
    1150: new URL('@/assets/img/263.svg', import.meta.url).href,
    1153: new URL('@/assets/img/266.svg', import.meta.url).href,
    1168: new URL('@/assets/img/281.svg', import.meta.url).href,
    1171: new URL('@/assets/img/284.svg', import.meta.url).href,
    1180: new URL('@/assets/img/293.svg', import.meta.url).href,
    1183: new URL('@/assets/img/296.svg', import.meta.url).href,
    1186: new URL('@/assets/img/299.svg', import.meta.url).href,
    1189: new URL('@/assets/img/302.svg', import.meta.url).href,
    1192: new URL('@/assets/img/305.svg', import.meta.url).href,
    1195: new URL('@/assets/img/308.svg', import.meta.url).href,
    1198: new URL('@/assets/img/311.svg', import.meta.url).href,
    1201: new URL('@/assets/img/314.svg', import.meta.url).href,
    1204: new URL('@/assets/img/317.svg', import.meta.url).href,
    1207: new URL('@/assets/img/320.svg', import.meta.url).href,
    1210: new URL('@/assets/img/323.svg', import.meta.url).href,
    1213: new URL('@/assets/img/326.svg', import.meta.url).href,
    1216: new URL('@/assets/img/329.svg', import.meta.url).href,
    1219: new URL('@/assets/img/332.svg', import.meta.url).href,
    1222: new URL('@/assets/img/335.svg', import.meta.url).href,
    1225: new URL('@/assets/img/338.svg', import.meta.url).href,
    1237: new URL('@/assets/img/350.svg', import.meta.url).href,
    1240: new URL('@/assets/img/353.svg', import.meta.url).href,
    1243: new URL('@/assets/img/356.svg', import.meta.url).href,
    1246: new URL('@/assets/img/359.svg', import.meta.url).href,
    1249: new URL('@/assets/img/362.svg', import.meta.url).href,
    1252: new URL('@/assets/img/365.svg', import.meta.url).href,
    1255: new URL('@/assets/img/368.svg', import.meta.url).href,
    1258: new URL('@/assets/img/371.svg', import.meta.url).href,
    1261: new URL('@/assets/img/374.svg', import.meta.url).href,
    1264: new URL('@/assets/img/377.svg', import.meta.url).href,
    1273: new URL('@/assets/img/386.svg', import.meta.url).href,
    1276: new URL('@/assets/img/389.svg', import.meta.url).href,
    1279: new URL('@/assets/img/392.svg', import.meta.url).href,
    1282: new URL('@/assets/img/395.svg', import.meta.url).href,
};

</script>

<style lang="scss" scoped>
.weather {
    padding: 2rem;
    width: 60%;
    margin: 1rem auto;

    &__horalocal {
        font-size: 14px;
    }

    &__forecast {
        padding: 0.5rem 1rem;
    }

    &__icon {
        filter: brightness(0) saturate(100%) invert(100%) sepia(99%) saturate(367%) hue-rotate(45deg) brightness(106%) contrast(102%);
        width: 3rem;

    }

    &__temp {
        font-size: 4rem;
    }

    &__minmax {
        font-size: 14px;

        p {
            margin: 0.5rem;
        }
    }

    &__info {
        display: grid;
        grid-template-columns: repeat(2, 1fr);
        grid-gap: 1rem;
        margin-top: 3rem;
    }

    &__card {
        display: flex;
        align-items: center;
        background: #634b66ff;
        padding: 1rem;
        border-radius: 10px;

        i {
            font-size: 1.5rem;
            margin-right: 1rem;
        }

        p {
            font-size: 14px;
            margin: 0.5rem;
        }
    }

    &__hour-icon {
        filter: brightness(0) saturate(100%) invert(100%) sepia(99%) saturate(367%) hue-rotate(45deg) brightness(106%) contrast(102%);
        padding-bottom: 1rem;
        width: 20px;
    }

    &__hour-card {
        background: #634b66ff;

    }

    &__day-card {
        background: #9590a8ff;
    }

    &__delete {

        cursor: pointer;

    }

}
</style>