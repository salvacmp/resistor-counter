<template>
    <div>
        <div class="resistor" v-if="props['5band'] == false">
            <div class="left"></div>
            <div :class="'band ' + bandMapper(props.band1)"></div>
            <div :class="'band ' + bandMapper(props.band2)"></div>
            <div :class="'band ' + multiplierMapper.get(String(props.multi))"></div>
            <div class="band spacer"></div>
            <div :class="'band ' + tolMapper.get(String(props.tolerance))"></div>
            <div class="right"></div>
        </div>
        <div class="resistor" v-if="props['5band'] == true">
            <div class="left"></div>
            <div :class="'band ' + bandMapper(props.band1)"></div>
            <div :class="'band ' + bandMapper(props.band2)"></div>
            <div :class="'band ' + bandMapper(props.band3)"></div>
            <div :class="'band ' + multiplierMapper.get(String(props.multi))"></div>
            <div :class="'band ' + tolMapper.get(String(props.tolerance))"></div>
            <div class="right"></div>
        </div>
    </div>
</template>
<script setup>
import { ref } from 'vue'
const props = defineProps(['5band', 'band1', 'band2', 'band3', 'multi', 'tolerance'])
const multiplierMapper = new Map();
const tolMapper = new Map();
const multiplierColorMap = {
    0: "black",
    1: "brown",
    2: "red",
    3: "orange",
    4: "yellow",
    5: "green",
    6: "blue",
    7: "violet",
    8: "grey",
    9: "white",
    10: "gold",
    11: "silver"
}
const toleranceColorMap = {

    0: "brown",
    1: "red",
    2: "green",
    3: "blue",
    4: "violet",
    5: "grey",
    6: "gold",
    7: "silver"
}
const multival = ['1','10','100','1000','10000','100000','1000000','10000000','100000000','1000000000','0.1','0.01']
const tolval = ['1','2','0.5','0.25','0.1','0.05','5','10']
multival.forEach((value,index)=>{
    multiplierMapper.set(value,multiplierColorMap[index]);
})
tolval.forEach((value2,index2)=>{
    console.log(value2,toleranceColorMap[index2])
    tolMapper.set(value2,toleranceColorMap[index2])
})
function bandMapper(value) {
    const colorMap = {
        0: "black",
        1: "brown",
        2: "red",
        3: "orange",
        4: "yellow",
        5: "green",
        6: "blue",
        7: "violet",
        8: "grey",
        9: "white",
    };

    return colorMap[value];
}
// function multiplierMapper(value){

//     let cval = value
//     return colorMap[cval];
// }
</script>
<style>
.resistor {
    font-size: 2em;

    >* {
        margin-right: -.3em;
        display: inline-block;
        background-color: hsla(37, 40%, 83%, 1);
        height: 3em;
        width: 2em;
    }

    .left,
    .right {
        border-radius: 10px;
    }

    .band {
        position: relative;
        width: 1.2em;
        height: 2.2em;
        margin-bottom: .4em;

        &:after {
            content: ' ';
            position: absolute;
            left: .3em;
            width: 0.5em;
            height: 2.2em;
        }
        &.spacer:after{
            background-color: hsla(37, 40%, 83%, 1);
        }
        &.black:after {
            background-color: hsl(0, 0%, 0%, 1);
        }

        &.brown:after {
            background-color: hsla(30, 100%, 29%, 1);
        }

        &.red:after {
            background-color: hsla(0, 100%, 50%, 1);
        }

        &.orange:after {
            background-color: hsla(30, 100%, 50%, 1);
        }

        &.yellow:after {
            background-color: hsla(60, 100%, 50%, 1);
        }

        &.green:after {
            background-color: hsla(120, 100%, 50%, 1);
        }

        &.blue:after {
            background-color: hsla(240, 100%, 50%, 1);
        }

        &.violet:after {
            background-color: hsla(274, 100%, 50%, 1);
        }

        &.grey:after {
            background-color: hsla(0, 0%, 50%, 1);
        }

        &.white:after {
            background-color: hsla(0, 100%, 100%, 1);
        }

        &.gold:after {
            background-color: hsla(46, 65%, 52%, 1);
        }

        &.silver:after {
            background-color: hsla(0, 0%, 75%, 1);
        }
    }
}
</style>