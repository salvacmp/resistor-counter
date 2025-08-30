<template>
  <v-app>
    <v-main>
      <v-container class="mt-4">
        <v-responsive class=" text-center">
          <h1 class=" font-weight-bold">Resistor Counter</h1>
          <v-row class="d-flex align-center justify-center">

            <div class="d-flex align-center justify-center mt-2">

              <v-switch class="" label="5 Warna" v-model="mode5"></v-switch>
            </div>
            <br>

          </v-row>
          <!-- <img v-if="!mode5" width="300" src="https://circuitdigest.com/sites/default/files/inlineimages/resistor-color-code.png" />
          <img v-if="mode5" width="300" src="https://circuitdigest.com/sites/default/files/inlineimages/5-band-resistor-color-code.png" /> -->
          
          <div v-if="!mode5"><Counter4 /></div>
          <div v-if="mode5"><Counter5 /></div>
          <v-footer> <h4>Copyright &copy; {{ new Date().getFullYear() }} Salvatore Cahyo </h4></v-footer>
        </v-responsive>
      </v-container>
    </v-main>
  </v-app>
</template>

<script setup>
import { ref } from 'vue'

import  Counter4 from '@/components/Counter4.vue'
import Counter5 from '@/components/Counter5.vue'
function mapValueToColor(value) {
      const colorMap = {
        0: "black",
        1: "brown",
        2: "red",
        3: "orange",
        4: "yellow",
        5: "green",
        6: "blue",
        7: "violet",
        8: "gray",
        9: "white",
      };

      return colorMap[value];
    }
const mode5 = ref(false)
// export default {
//   data: () => ({
//     mode5: false,
//   }),
//   components: {
//     Counter4
//   }
// }

</script>
