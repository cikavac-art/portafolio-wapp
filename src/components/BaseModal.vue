<template>
    <div v-show="modalActive">
        <div class="info_wrapper d-flex justify-content-center align-items-center">
            <div v-if="modalActive" class="info_box p-3 text-coffee-bean">
                <slot />
                <button class="info_button align-self-end" @click="$emit('close-modal')">
                    Cerrar
                </button>
            </div>
        </div>
    </div>
</template>

<script setup>
defineEmits(["close-modal"]);
defineProps({
    modalActive: {
        type: Boolean,
        default: false,
    },
});

</script>

<style lang="scss" scoped>
    .info_wrapper {
        position: fixed;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        z-index: 1000;
    }

    .info_box {
        width: 500px;
        display: flex;
        flex-direction: column;
        align-items: center;
    }
</style>