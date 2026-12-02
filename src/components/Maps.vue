<template>
	<div class="event">
		<div class="name">
			<h1>{{ map.name }}</h1>
		</div>
		<img class="thumbnail" :src="map.path" />
		<a @click.prevent="selectMap">Select this Map</a>
	</div>
</template>

<script>
import MapModal from "@/components/modals/MapModal.vue";

export default {
	name: "Map",
	components: {
		MapModal,
	},
	props: {
		map: {
			type: Object,
			required: true,
		},
	},
	data() {
		return {
			removeMd,
		};
	},
	computed: {
	},
	methods: {
		selectMap() {
			this.$emit('select-map', this.map)
		}
	}
}
</script>
