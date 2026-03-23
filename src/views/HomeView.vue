<template>
    <div class="container">
        <div class="row justify-content-center">
            <div class="col-md-6">
                <div class="search-container">
                    <input 
                        type="text" 
                        v-model="searchQuery" 
                        class="form-control search-input" 
                        placeholder="Busca tu ciudad...">
                    <i class="bi bi-search search-icon"></i>
                </div>
                <div v-if="searchResults.length > 0" class="search-results">
                    <div 
                        v-for="result in searchResults" 
                        :key="`${result.name}-${result.country}`"
                        class="result-item"
                        @click="previewCity(result)"
                    >
                        <span class="result-city">{{ result.name }}</span>
                        <span class="result-region">{{ result.region }}</span>
                        <span class="result-country">{{ result.country }}</span>
                    </div>
                </div>
            </div>
        </div>
    </div>
</template>

<script setup>
import { ref, watch } from "vue";
import axios from "axios";
import { useRouter } from "vue-router";

const router = useRouter();
const previewCity = (result) => {
    console.log(result);
    const city = result.name;
    const country = result.country;
    router.push({
        name: "cityView",
        params: { country: country, city: city },
        query: {
            region: result.region,
            id: result.id,
            preview: true,
        },
    });
}

const searchQuery = ref("");
const queryTimeOut = ref(null);
const searchResults = ref([]);
const apiKey = import.meta.env.VITE_API_KEY;


const getSearchResults = async () => {
    if (searchQuery.value.trim() === "") {
        searchResults.value = [];
        return;
    }
    
    try {
        const response = await axios.get(
            `http://api.weatherapi.com/v1/search.json?key=${apiKey}&q=${searchQuery.value}`
        );
        searchResults.value = response.data;
    } catch (error) {
        console.error("Error recuperando informacion:", error);
        searchResults.value = [];
    }
};

watch(searchQuery, () => {
    clearTimeout(queryTimeOut.value);
    queryTimeOut.value = setTimeout(() => {
        getSearchResults();
    }, 300);
});


</script>

<style lang="scss" scoped>
.search-results {
    margin-top: 10px;
    border-radius: 10px;
    overflow: hidden;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
    
    .result-item {
        display: flex;
        justify-content: space-between;
        align-items: center;
        padding: 12px 20px;
        background-color: #e5ffdeff;
        border-bottom: 1px solid #e9ecef;
        cursor: pointer;
        transition: background-color 0.2s;
        
        &:hover {
            background-color: #bbcbcbff;
        }
        
        &:last-child {
            border-bottom: none;
        }
    }
    
    .result-city {
        font-weight: 500;
        color: #333;
    }

    .result-region {
        font-weight: 500;
        color: #333;
    }
    
    .result-country {
        font-size: 0.9rem;
        color: #888;
    }
}
</style>
