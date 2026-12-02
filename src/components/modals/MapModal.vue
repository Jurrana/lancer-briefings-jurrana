<template>
	<div class="event-modal">
		<div class="event-header-container">
			<div class="section-header clipped-medium-backward-bio">
				<h1>THE MAP</h1>
			</div>
			<div class="rhombus-back">&nbsp;</div>
		</div>
		<div class="event">
			<div class="name">
				<h1>{{ map.name }}</h1>
			</div>
			<img :src="map.path"/>
			<vue-markdown-it :source="map.content" class="markdown" />
		</div>
	</div>
</template>

<script>
import { VueMarkdownIt } from '@f3ve/vue-markdown-it';

export default {
	name: "MapModal",
	components: {
		VueMarkdownIt,
	},
	props: {
		map: {
			type: Object,
			required: true,
		},
	},
};
</script>
