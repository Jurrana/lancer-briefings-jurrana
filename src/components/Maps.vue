<template>
	<div class="event">
		<div class="name">
			<h1>{{ map.name }}</h1>
		</div>
		<img class="thumbnail" :src="map.path" />
		<div class="preview">
			{{ getPreview }}
		</div>
		<a @click.prevent="selectMap">Select this Map</a>
	</div>
</template>

<script>
import MapModal from "@/components/modals/MapModal.vue";

import removeMd from "remove-markdown";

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
		getPreview() {
			return this.removeMd(this.event.content).substring(0, 200) + "...";
		},
	
	},
	methods: {
		selectMap() {
			this.$emit('select-map', this.map)
		}
	}
}
</script>
