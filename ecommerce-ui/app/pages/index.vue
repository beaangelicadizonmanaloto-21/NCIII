<template>
  <v-container>
    <!-- Header -->
    <v-app-bar color="blue">Online Buying!</v-app-bar>



    <!-- Body/content -->
     <v-row>
        <v-col>
            <h1> Products</h1>
                <p> Browse product, add to cart, and checkout</p>
        </v-col>
     </v-row>

    <!-- Items -->

     <v-row>
        <v-col cols="12" md="3" v-for="item in products" :key="item"> 
            <v-card elevation="5">
                <v-img 
                height="150"
                src="https://placehold.co/600x400?text=Product"
                cover
                >

                </v-img>
                <v-card-title>{{ item.name }}</v-card-title>
                <v-card-text>{{ item.price }}</v-card-text>
                <v-card-actions>
                    <v-btn color="black" variant="flat" block>Add To Cart</v-btn>
                </v-card-actions>
            </v-card>
        </v-col>
     </v-row>




    <!-- Navigation Drawer/Cart -->

  </v-container>
</template>

<script lang="ts" setup>
//@ts-nocheck
const config = useRuntimeConfig();
const product = ref ([]);



// 1. fetch product
 async function fetchProducts () {
    try {
        const response = await $fetch("/api/products",{
            baseURL: "http://localhost:1337/"
        });

        console.log(response.data);
        products.value = response.data

    } catch (err){
  console.error("failed to Load Products");

    }

}

// 2. Add To Cart





// 3. Submit Order




// 4. Remove from cart



onMounted(() => {
  fetchProducts();
});
</script>

<style>

</style>