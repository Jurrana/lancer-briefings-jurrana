<template>
	<div id="eventsView" :class="{ animate: animateView }" :style="{ 'animation-delay': animationDelay }" class="content-container">
		<section id="events" :class="{ animate: animate }" class="section-container">
			<div class="section-header clipped-medium-backward">
				<img src="/icons/map-search-outline.svg" />
				<h1>MAPS LIST</h1>
			</div>
			<div class="section-content-container">
				<div class="events-list-container">
					<Maps
						v-for="item in maps"
						:key="item.title"
						:event="item"
						:animate="animate"
						@select-map="selectMap(item)" />
				</div>
			</div>
		</section>
		<section id="event-viewer" :class="{ animate: animate }" class="section-container">
			<div style="height: 52px; overflow: hidden">
				<div class="section-header clipped-medium-backward-events-logs">
					<img src="/icons/license.svg" />
					<h1>MAP</h1>
				</div>
				<div class="rhombus-back">&nbsp;</div>
			</div>
			<div class="section-content-container extra-margins">
				<div class="event" v-if="selectedMap.title">
					<div class="name">
						{{ selectedMap }}
					</div>
				</div>
			</div>
		</section>
	</div>
</template>

<script>
import { VueMarkdownIt } from '@f3ve/vue-markdown-it';
import Maps from "@/components/Maps.vue";

export default {
	components: {
		VueMarkdownIt,
		Maps,
	},
	props: {
		animate: {
			type: Boolean,
			required: true,
		},
		maps: {
			type: Array,
			required: true,
		},
	},
	data() {
		return {
			selectedMap:{
				type: Object,
			}
		};
	},
	methods: {
		selectMap(map) {
			this.selectedMap = map;
		}
	}
};
</script>
