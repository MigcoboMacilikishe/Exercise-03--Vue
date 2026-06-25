<template>
  <div class="app-shell">
    <HeaderBar
      title="Homes & Beyond"
      :total-count="properties.length"
      :active-count="availableCount"
    />

    <main class="content">
      <section class="controls">
        <label class="search-field" for="property-search">
          <span>Search</span>
          <input id="property-search" v-model="searchQuery" placeholder="Search by title or location" />
        </label>

        <label class="sort-field" for="sort-order">
          <span>Sort by price</span>
          <select id="sort-order" v-model="sortOrder">
            <option value="lowToHigh">Low to high</option>
            <option value="highToLow">High to low</option>
          </select>
        </label>
      </section>

      <section class="results-summary">
        <p>{{ filteredProperties.length }} listings shown</p>
        <p class="hint">Tap the heart to save favourite properties.</p>
      </section>

      <section v-if="filteredProperties.length" class="card-grid">
        <PropertyCard
          v-for="property in filteredProperties"
          :key="property.id"
          :property="property"
          :is-bookmarked="bookmarkedIds.includes(property.id)"
          @toggle-bookmark="toggleBookmark(property.id)"
        />
      </section>

      <section v-else class="empty-state">
        <h2>No matches yet</h2>
        <p>Try a different search term or browse another part of the city.</p>
      </section>
    </main>
  </div>
</template>

<script>
import HeaderBar from './components/HeaderBar.vue';
import PropertyCard from './components/PropertyCard.vue';

export default {
  name: 'App',
  components: {
    HeaderBar,
    PropertyCard,
  },
  data() {
    return {
      searchQuery: '',
      sortOrder: 'lowToHigh',
      bookmarkedIds: [],
      properties: [
        {
          id: 1,
          title: 'Harbour View Loft',
          location: 'V&A Waterfront',
          price: 2450,
          type: 'Apartment',
          image: 'https://images.unsplash.com/photo-1502672260266-1c1ef2d93688?auto=format&fit=crop&w=900&q=80',
          available: true,
        },
        {
          id: 2,
          title: 'Camps Bay Escape',
          location: 'Camps Bay',
          price: 3200,
          type: 'Villa',
          image: 'https://images.unsplash.com/photo-1494526585095-c41746248156?auto=format&fit=crop&w=900&q=80',
          available: false,
        },
        {
          id: 3,
          title: 'Garden Cottage',
          location: 'Constantia',
          price: 1880,
          type: 'Cottage',
          image: 'https://images.unsplash.com/photo-1512918728675-ed5a9ecdebfd?auto=format&fit=crop&w=900&q=80',
          available: true,
        },
        {
          id: 4,
          title: 'Sea Point Studio',
          location: 'Sea Point',
          price: 1650,
          type: 'Studio',
          image: 'https://images.unsplash.com/photo-1484154218962-a197022b5858?auto=format&fit=crop&w=900&q=80',
          available: true,
        },
        {
          id: 5,
          title: 'Table Mountain Retreat',
          location: 'Llandudno',
          price: 4100,
          type: 'House',
          image: 'https://images.unsplash.com/photo-1448630360428-65456885c650?auto=format&fit=crop&w=900&q=80',
          available: true,
        },
        {
          id: 6,
          title: 'City Light Apartment',
          location: 'Woodbridge Island',
          price: 2210,
          type: 'Apartment',
          image: 'https://images.unsplash.com/photo-1460317442991-0ec209397118?auto=format&fit=crop&w=900&q=80',
          available: false,
        },
      ],
    };
  },
  computed: {
    filteredProperties() {
      const query = this.searchQuery.trim().toLowerCase();
      const filtered = this.properties.filter((property) => {
        const searchableText = `${property.title} ${property.location}`.toLowerCase();
        return searchableText.includes(query);
      });

      return [...filtered].sort((a, b) => {
        if (this.sortOrder === 'highToLow') {
          return b.price - a.price;
        }
        return a.price - b.price;
      });
    },
    availableCount() {
      return this.properties.filter((property) => property.available).length;
    },
  },
  methods: {
    toggleBookmark(id) {
      if (this.bookmarkedIds.includes(id)) {
        this.bookmarkedIds = this.bookmarkedIds.filter((bookmarkId) => bookmarkId !== id);
        return;
      }
      this.bookmarkedIds.push(id);
    },
  },
};
</script>
