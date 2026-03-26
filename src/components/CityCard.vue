<template>
    <div class="weather-widget d-flex py-2 px-3 bg-coffee-bean rounded-3 text-frosted-mint">
        <div class="d-flex flex-column flex-fill flex-grow-1">
            <h2 class="fs-4">{{ city.city }}</h2>
            <h3 class="fs-5">{{ city.country }}</h3>
        </div>

        <div class="d-flex flex-column gap-2">
            <p class="fs-2 align-self-end">
                {{ Math.round(city.weather.current.temp_c) }}&deg;
            </p>
            <div class="flex gap-2">
                <span class="fs-6">
                    Max:
                    {{ Math.round(city.weather.forecast.forecastday[0].day.maxtemp_c) }}&deg;
                </span>
                <span class="fs-6">
                    Min:
                    {{ Math.round(city.weather.forecast.forecastday[0].day.mintemp_c) }}&deg;
                </span>
            </div>

        </div>
    </div>
</template>

<script setup>
defineProps({
    city: {
        type: Object,
        default: () => { },
    },
});

</script>

<style lang="scss" scoped>

.weather-widget {
    cursor: pointer;
}

</style>