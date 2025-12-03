<script setup>
import { computed } from 'vue';

const props = defineProps({
    id: String,
    disabled: Boolean,
    value: String,
    correctAnswer: String
})
const model = defineModel()
const classes = computed(() => ({
    right: props.disabled && props.value === props.correctAnswer,
    wrong: props.disabled && props.value !== props.correctAnswer && model.value === props.value
}))

</script>

<template>
    <label :for="id" :class="classes">
        <input :disabled="disabled" :id="id" type="radio" name="answer" v-model="model" :value="value">
            {{ value }}
        </input>
    </label>
</template>

<style>
.right {
    color: green;
}
.wrong{
    color: red;
}
</style>
