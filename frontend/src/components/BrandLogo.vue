<script setup>
import mark from "../questflows/icons/sign.svg";
defineProps({ compact: Boolean });
defineEmits(["home"]);
</script>
<template>
	<a
		class="brand identity"
		:class="{ 'identity-compact': compact }"
		href="/nesscale-sign"
		:aria-label="__('Open E-Sign home')"
		@click.prevent="$emit('home')"
	>
		<img class="identity-symbol" :src="mark" alt="" />
		<span class="identity-name">Open E-Sign<small v-if="!compact">{{ __("for ERPNext") }}</small></span>
	</a>
</template>
