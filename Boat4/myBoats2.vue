<input
    type="text"
    id="searchBoat"
    class="form-control"
    v-model="searchBoat"
    placeholder="Search by license number"
    aria-label="Search My boats"
/>


<div v-if="filteredBoats.length === 0"
     class="text-white py-3">
    No boats found matching your search.
</div>


<BoatCard v-for="boat in boats"
          :key="boat.boatId"
          :boat="boat" />


<script>
import { ref, computed, watch } from "vue";


const allBoats = (window.fakeBoatData ?? []).slice(0, howManyFakeBoats);

// Search
const searchBoat = ref("");

const filteredBoats = computed(() => {
    const search = searchBoat.value.trim().toLowerCase();

    if (!search) {
        return allBoats;
    }

    return allBoats.filter(boat =>
        boat.licenseNumber?.toLowerCase().includes(search)
    );
});

// Pagination
const pageSize = 3;
const currentPage = ref(1);

// Reset pagination whenever the search changes
watch(searchBoat, () => {
    currentPage.value = 1;
});

const totalPages = computed(() =>
    Math.ceil(filteredBoats.value.length / pageSize)
);

const boats = computed(() => {
    const start = (currentPage.value - 1) * pageSize;

    return filteredBoats.value.slice(
        start,
        start + pageSize
    );
});

// For the Showing section
const startItem = computed(() => {
    if (filteredBoats.value.length === 0) {
        return 0;
    }

    return ((currentPage.value - 1) * pageSize) + 1;
});

const endItem = computed(() => {
    return Math.min(
        currentPage.value * pageSize,
        filteredBoats.value.length
    );
});

const totalItems = computed(() => {
    return filteredBoats.value.length;
});

</script>