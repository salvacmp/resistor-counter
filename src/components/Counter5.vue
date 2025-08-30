<template>
  <div>
    <Resistor :5band="true" :band1="band1" :band2="band2" :band3="band3" :multi="multiplier" :tolerance="tolerance"/>
    <h2>Resistor: {{ resistorCount }}</h2>
    <v-table density="compact">
      <thead>
        <tr>
          <th class="text-center">
            Gelang 1
          </th>
          <th class="text-center">
            Gelang 2
          </th>
          <th class="text-center">
            Gelang 3
          </th>
          <th class="text-center">
            Multiplier
          </th>
          <th class="text-center">
            Tolerance
          </th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>
            <h5>a</h5>
          </td>
          <td>
            <h5>b</h5>
          </td>
          <td>
            <h5>c</h5>
          </td>
          <td>
            <h5>d</h5>
          </td>
          <td>
            <h5>e</h5>
          </td>
        </tr>
        <tr>
          <td>
            <v-btn color="black" @click="band1 = 0" size="small">
              Hitam
            </v-btn>
          </td>
          <td>
            <v-btn color="black" @click="band2 = 0" size="small">
              Hitam
            </v-btn>
          </td>
          <td>
            <v-btn color="black" @click="band3 = 0" size="small">
              Hitam
            </v-btn>
          </td>
          <td>
            <v-btn color="black" @click="multiplier = 1" size="small">
              x1
            </v-btn>
          </td>
          <td>

          </td>
        </tr>

        <tr>
          <td>
            <v-btn color="brown" @click="band1 = 1" size="small">
              Coklat
            </v-btn>
          </td>
          <td>
            <v-btn color="brown" @click="band2 = 1" size="small">
              Coklat
            </v-btn>
          </td>
          <td>
            <v-btn color="brown" @click="band3 = 1" size="small">
              Coklat
            </v-btn>
          </td>
          <td>
            <v-btn color="brown" @click="multiplier = 10" size="small">
              10Ω
            </v-btn>
          </td>
          <td>
            <v-btn color="brown" @click="tolerance = 1" size="small">
              ±1%
            </v-btn>
          </td>
        </tr>

        <tr>
          <td>
            <v-btn color="red" @click="band1 = 2" size="small">
              Merah
            </v-btn>
          </td>
          <td>
            <v-btn color="red" @click="band2 = 2" size="small">
              Merah
            </v-btn>
          </td>
          <td>
            <v-btn color="red" @click="band3 = 2" size="small">
              Merah
            </v-btn>
          </td>
          <td>
            <v-btn color="red" @click="multiplier = 100" size="small">
              100Ω
            </v-btn>
          </td>
          <td>
            <v-btn color="red" @click="tolerance = 2" size="small">
              ±2%
            </v-btn>
          </td>
        </tr>

        <tr>
          <td>
            <v-btn color="orange" @click="band1 = 3" size="small">
              Jingga
            </v-btn>
          </td>
          <td>
            <v-btn color="orange" @click="band2 = 3" size="small">
              Jingga
            </v-btn>
          </td>
          <td>
            <v-btn color="orange" @click="band3 = 3" size="small">
              Jingga
            </v-btn>
          </td>
          <td>
            <v-btn color="orange" @click="multiplier = 1000" size="small">
              1KΩ
            </v-btn>
          </td>
          <td>
          </td>
        </tr>

        <tr>
          <td>
            <v-btn color="yellow" @click="band1 = 4" size="small">
              Kuning
            </v-btn>
          </td>
          <td>
            <v-btn color="yellow" @click="band2 = 4" size="small">
              Kuning
            </v-btn>
          </td>
          <td>
            <v-btn color="yellow" @click="band3 = 4" size="small">
              Kuning
            </v-btn>
          </td>
          <td>
            <v-btn color="yellow" @click="multiplier = 10000" size="small">
              10KΩ
            </v-btn>
          </td>
          <td>
          </td>
        </tr>

        <tr>
          <td>
            <v-btn color="green" @click="band1 = 5" size="small">
              Hijau
            </v-btn>
          </td>
          <td>
            <v-btn color="green" @click="band2 = 5" size="small">
              Hijau
            </v-btn>
          </td>
          <td>
            <v-btn color="green" @click="band3 = 5" size="small">
              Hijau
            </v-btn>
          </td>
          <td>
            <v-btn color="green" @click="multiplier = 100000" size="small">
              100KΩ
            </v-btn>
          </td>
          <td>
            <v-btn color="green" @click="tolerance = 0.5" size="small">
              ±0.5%
            </v-btn>
          </td>
        </tr>

        <tr>
          <td>
            <v-btn color="indigo" @click="band1 = 6" size="small">
              Biru
            </v-btn>
          </td>
          <td>
            <v-btn color="indigo" @click="band2 = 6" size="small">
              Biru
            </v-btn>
          </td>
          <td>
            <v-btn color="indigo" @click="band3 = 6" size="small">
              Biru
            </v-btn>
          </td>
          <td>
            <v-btn color="indigo" @click="multiplier = 1000000" size="small">
              1MΩ
            </v-btn>
          </td>
          <td>
            <v-btn color="indigo" @click="tolerance = 0.25" size="small">
              ±0.25%
            </v-btn>
          </td>
        </tr>

        <tr>
          <td>
            <v-btn color="deep-purple" @click="band1 = 7" size="small">
              Ungu
            </v-btn>
          </td>
          <td>
            <v-btn color="deep-purple" @click="band2 = 7" size="small">
              Ungu
            </v-btn>
          </td>
          <td>
            <v-btn color="deep-purple" @click="band3 = 7" size="small">
              Ungu
            </v-btn>
          </td>
          <td>
            <v-btn color="deep-purple" @click="multiplier = 10000000" size="small">
              10MΩ
            </v-btn>
          </td>
          <td>
            <v-btn color="deep-purple" @click="tolerance = 0.10" size="small">
              ±0.10%
            </v-btn>
          </td>
        </tr>

        <tr>
          <td>
            <v-btn color="grey-darken-3" @click="band1 = 7" size="small">
              Abu-abu
            </v-btn>
          </td>
          <td>
            <v-btn color="grey-darken-3" @click="band2 = 7" size="small">
              Abu-abu
            </v-btn>
          </td>
          <td>
            <v-btn color="grey-darken-3" @click="band3 = 7" size="small">
              Abu-abu
            </v-btn>
          </td>
          <td>
            <v-btn color="grey-darken-3" @click="multiplier = 100000000" size="small">
              100MΩ
            </v-btn>
          </td>
          <td>
            <v-btn color="grey-darken-3" @click="tolerance = 0.05" size="small">
              ±0.05%
            </v-btn>
          </td>
        </tr>

        <tr>
          <td>
            <v-btn color="white" @click="band1 = 9" size="small">
              Putih
            </v-btn>
          </td>
          <td>
            <v-btn color="white" @click="band2 = 9" size="small">
              Putih
            </v-btn>
          </td>
          <td>
            <v-btn color="white" @click="band3 = 9" size="small">
              Putih
            </v-btn>
          </td>
          <td>
            <v-btn color="white" @click="multiplier = 1000000000" size="small">
              1GΩ
            </v-btn>
          </td>
          <td>

          </td>
        </tr>

        <tr>
          <td>
            <h4>Emas</h4>
          </td>
          <td>
          </td>
          <td>
          </td>
          <td>
            <v-btn color="amber-accent-2" @click="multiplier = 0.1" size="small">
              0.1Ω
            </v-btn>
          </td>
          <td>
            <v-btn color="amber-accent-2" @click="tolerance = 5" size="small">
              ±5%
            </v-btn>
          </td>
        </tr>

        <tr>
          <td>
            <h4>Silver</h4>
          </td>
          <td>
          </td>
          <td>
          </td>
          <td>
            <v-btn color="blue-grey-darken-1" @click="multiplier = 0.01" size="small">
              0.01Ω
            </v-btn>
          </td>
          <td>
            <v-btn color="blue-grey-darken-1" @click="tolerance = 10" size="small">
              ±10%
            </v-btn>
          </td>
        </tr>

      </tbody>
    </v-table>
  </div>
</template>
<script setup>

import { ref, computed } from 'vue'
import Resistor from './Resistor.vue';
let band1 = ref(1)
let band2 = ref(1)
let band3 = ref(1)
let multiplier = ref(1)
let tolerance = ref(1)
var SI_SYMBOL = ["", "K", "M", "G", "T", "P", "E"];

function abbreviateNumber(number){

    // what tier? (determines SI symbol)
    var tier = Math.log10(Math.abs(number)) / 3 | 0;

    // if zero, we don't need a suffix
    if(tier == 0) return number;

    // get suffix and determine scale
    var suffix = SI_SYMBOL[tier];
    var scale = Math.pow(10, tier * 3);

    // scale the number
    var scaled = number / scale;

    // format number and add suffix
    return scaled.toFixed(1) + suffix;
}

function thSplitter(value){
  if(value>=1000){
    console.log(value/1000)
    let divide= String(value/1000)
    console.log(divide.split('.'))
    if(divide.split('.')[1] == undefined){
      return divide.split('.')[0]+'K'
    }else{
      return divide.split('.')[0]+'K'+ divide.split('.')[1]
    }

  }else{
    return value
  }
}
let resistorCount = computed(() => {
  let band = '' + band1.value + band2.value + band3.value
  return abbreviateNumber(band*multiplier.value)+' Ω ±'+tolerance.value + '%'
})
</script>
