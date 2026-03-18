<template>
    <div id="clock" class="reloj ms-3">
        <div class="reloj__display">
            <div class="reloj__ampm">{{ ampm }}</div>
            <div class="reloj__digits">
                <div v-for="(pos, index) in positions" :key="index" :class="getDigitClass(pos)">
                    <span v-if="pos !== ':'" v-for="i in 7" :key="i" :class="'d' + i"></span>
                    <div v-else class="dots"></div>
                </div>
            </div>
        </div>
    </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const ampm = ref('')
const digits = ref({
    h1: '', h2: '', m1: '', m2: '', s1: '', s2: ''
})

const digit_to_name = 'zero one two three four five six seven eight nine'.split(' ')

const positions = [
    'h1', 'h2', ':', 'm1', 'm2', ':', 's1', 's2'
]

const getDigitClass = (pos) => {
    if (pos === ':') return 'dots'
    return digits.value[pos]
}

const updateTime = () => {
    const now = new Date()
    const hours = now.getHours() % 12 || 12
    const minutes = now.getMinutes()
    const seconds = now.getSeconds()
    const isPM = now.getHours() >= 12

    const timeString = `${hours.toString().padStart(2, '0')}${minutes.toString().padStart(2, '0')}${seconds.toString().padStart(2, '0')}`

    digits.value.h1 = digit_to_name[timeString[0]]
    digits.value.h2 = digit_to_name[timeString[1]]
    digits.value.m1 = digit_to_name[timeString[2]]
    digits.value.m2 = digit_to_name[timeString[3]]
    digits.value.s1 = digit_to_name[timeString[4]]
    digits.value.s2 = digit_to_name[timeString[5]]

    ampm.value = isPM ? 'PM' : 'AM'
}

onMounted(() => {
    updateTime()
    setInterval(updateTime, 1000)
})
</script>

