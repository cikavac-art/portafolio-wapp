<template>
    <div class="text-center">
        <Suspense>
            <AsyncCityView />
            <template #fallback>
                <p>Cargando...</p>
            </template>
        </Suspense>
    </div>
</template>

<script setup>
import AsyncCityView from '@/components/AsyncCityView.vue';


</script>

<style lang="scss" scoped>

</style>