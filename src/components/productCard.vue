<script setup lang="ts">
import { ref } from "vue";
import starIcon from "@/assets/img/star.svg";

const product = ref({
  id: "1",
  title: "Premium Cotton Hoodie",
  author: "Calvin Klein",
  description:
    "Boba etiam ut bulla tea est potus dilectus singulari compositione saporum et textuum, quae in Taiwan annis 1980 orta sunt. Boba refert ad pilas masticas tapiocas in fundo potus inventas, quae typice lacte tea nigro sapiuntur. Boba phaenomenon.",
  price: 119.99,
  oldPrice: 149.99,
  rating: 4.7,
  reviews: 124,
  sizes: ["XS", "S", "M", "L", "XL"],
  image: "https://images.unsplash.com/photo-1556821840-3a63f95609a7",
});

const selectedItemSize = ref("");

function selectedSize(size: string) {
  selectedItemSize.value = size;
}

const nameButton = ref("Add To Cart");

function changeButtonState() {
  nameButton.value = "Added";

  setTimeout(() => {
    nameButton.value = "Add To Cart";
  }, 1500);
}
</script>

<template>
  <div class="product__card">
    <picture>
      <img
        width="280"
        height="370"
        :src="product.image"
        :alt="product.title"
        fetchpriority="high"
      />
    </picture>

    <div>
      <p class="product__designer">{{ product.author }}</p>
      <h3>{{ product.title }}</h3>
      <div class="product__first-part">
        <p>
          <span class="old__price">£{{ product.oldPrice }}</span>
          <span class="price">£{{ product.price }}</span>
        </p>
        <p>
          <span class="sold">{{ product.reviews }} Sold</span>
          <span class="rating"
            ><img :src="starIcon" alt="star" /> {{ product.rating }}</span
          >
        </p>
      </div>

      <div class="product__second-part">
        <p class="product__description">
          <span>Description:</span>
          {{ product.description }}
        </p>

        <div class="size__block">
          <p>
            Size:
            <span class="selected__size">
              {{ selectedItemSize }}
            </span>
          </p>

          <ul class="all-sizes">
            <li
              class="size"
              :class="{ selected: selectedItemSize === value }"
              @click="selectedSize(value)"
              v-for="value in product.sizes"
              :key="value"
            >
              {{ value }}
            </li>
          </ul>
        </div>
      </div>

      <button
        type="button"
        @click="changeButtonState"
        :disabled="selectedItemSize === ''"
        class="product__button"
        :class="{ disabled: selectedItemSize === '' }"
      >
        {{ nameButton }}
      </button>

      <span class="product__delivery">Delivery T&C</span>
    </div>
  </div>
</template>

<style lang="scss">
@use "@/assets/productCard.scss";
</style>
