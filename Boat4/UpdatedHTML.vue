<div class="d-flex flex-column-reverse flex-md-row
            align-items-center justify-content-md-between
            gap-2 mt-3"
     v-if="totalPages > 1">

    <div class="text-white text-center text-md-start">
        Showing
        <span>{{ startItem }}</span> to
        <span>{{ endItem }}</span> of
        <span>{{ totalItems }}</span> items
    </div>

    <div class="d-flex justify-content-center">
        <BoatPagination v-model:current-page="currentPage"
                        :total-pages="totalPages" />
    </div>

</div>