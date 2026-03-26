<template>
    <div class="container">
        <div class="row justify-content-center">
            <div class="col-md-6">
                <div class="search-container mb-3">
                    <input 
                        type="text" 
                        v-model="searchQuery"
                        @input="getSearchResults" 
                        class="form-control search-input" 
                        placeholder="Busca tu ciudad...">
                    <i class="bi bi-search search-icon"></i>
                </div>
                <div v-if="searchResults" class="search-results">
                    <span v-if="searchError" class="result-city">Algo salió mal, intente nuevamente.</span>
                    <span v-if="!searchError && searchResults.length === 0" class="result-city">No se encontraron resultados, intente nuevamente.</span>
                    <div 
                        v-for="result in searchResults" 
                        :key="result.id"
                        class="result-item"
                        @click="previewCity(result)"
                    >
                        <span class="result-city">{{ result.name }}</span>
                        <span class="result-region">{{ result.region }}</span>
                        <span class="result-country">{{ result.country }}</span>
                    </div>
                </div>

                <div class="city-card d-flex">
                    <Suspense>
                        <CityList />
                        <template #fallback>
                            <p>Cargando...</p>

                        </template>
                    </Suspense>
                </div>
            </div>
        </div>
    </div>
</template>

<script setup>
import { ref } from "vue";
import axios from "axios";
import { useRouter } from "vue-router";
import CityList from "@/components/CityList.vue";

const router = useRouter();
const previewCity = (result) => {
    console.log(result);
    const city = result.name;
    const country = result.country;
    router.push({
        name: "cityView",
        params: { country: country, city: city },
        query: {
            id: result.id,
            preview: true,
        },
    });
}

const searchQuery = ref("");
const queryTimeOut = ref(null);
const searchResults = ref(null);
const searchError = ref(null);
const apiKey = import.meta.env.VITE_API_KEY;


const getSearchResults = () => {
    clearTimeout(queryTimeOut.value);
    queryTimeOut.value = setTimeout(async() => {
        if (searchQuery.value !== '') {
            try {
                const result = await axios.get(
                    `http://api.weatherapi.com/v1/search.json?key=${apiKey}&q=${searchQuery.value}&lang=es`
                );
                searchResults.value = result.data;
            } catch {
                searchError.value = true;
            }
            return;
        }
        searchResults.value = null;
    }, 300);
};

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

.city-card {
    flex-direction: column;
    gap: 1rem;
}
</style>
