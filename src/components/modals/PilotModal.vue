<template>
	<div class="pilot-modal">
		<div class="pilot-header-container">
			<div class="section-header clipped-medium-backward-bio">
				<img src="/icons/pilot.svg" />
				<h1>{{ pilot.name }} [{{ pilot.callsign }}]</h1>
			</div>
			<div class="rhombus-back">&nbsp;</div>
		</div>
		<div class="pilot markdown">
			<div v-html="getHistory()"/>
		<div class="row flex-container-cols">
            <div class="col col-share">
                <span><h2>BOND</h2></span>
                <div class="chip-container">
                  <span class="chip"><h3><i aria-hidden="true" class="v-icon notranslate mdi mdi-cards-playing-outline" style="margin-right: 4px;"></i>{{ 
                    bond.name }}</h3></span>
		        	<br>
                </div>
			</div>
            <div class="col col-share">
                <span>EXPERIENCE</span>
                <br>
                <div class="chip-container">
                  <span class="chip"><i aria-hidden="true" class="v-icon notranslate mdi mdi-star" style="margin-right: 2px;"></i>{{
                	pilot.xp }}/8</span>
                </div>
            </div>
            <div class="col col-share">
                <span>STRESS</span>
                <br>
                <div class="chip-container">
                  <span class="chip"><i aria-hidden="true" class="v-icon notranslate mdi mdi-head-flash-outline" style="margin-right: 2px;"></i>{{
                    pilot.stress }}/8</span>
                </div>
			</div>
            <!--<div class="col col-share">
                <span>STRESS</span>
                <br>
                <div class="chip-container">
					<ProgressBar :max="8" :value="2" :color="0xFFF40156"/>
                </div>
			</div>-->
            <div class="col col-share">
                <span>STATUS</span>
                <br>
                <div class="chip-container">
                  <span class="chip"><i aria-hidden="true" class="v-icon notranslate cci cci-pilot theme--dark grey--text" style="margin-right: 2px; margin-bottom: 2px;"></i>{{
                    brokenStatus() }}</span>
                </div>
			</div>
		</div>
		<div class="row flex-container-cols">
            <!--<div class="col col-share">
                <span>Burden</span>
                <br>
                <div class="chip-container">
					<Burden v-for="item in burdens" :key="item.title" :burden="item" />
                </div>
			</div>-->
            <div class="col col-share">
                <div v-html="checkBurden()"/>
                <div class="chip-container" v-for="burden in pilot.burdens" :key="burden.id">
                  <span class="chip"
                    v-html="getBurden(burden)" />
                </div>
	            <br>
			</div>					
		</div>			
	</div>
	</div>
	<div class="pilot-modal portrait">
		<div class="pilot-header-container">
			<div class="section-header clipped-medium-backward-pilot">
				<img src="/icons/portrait.svg" />
				<h1>Pilot Artwork</h1>
			</div>
			<div class="rhombus-back">&nbsp;</div>
		</div>
		<div class="pilot">
			<img :src="pilotPortrait" class="portrait" />
		</div>
	</div>
</template>

<script>
import { VueMarkdownIt } from '@f3ve/vue-markdown-it';
import Typer from '@/components/Typer.vue';

import ProgressBar from '@/components/ProgressBar.vue';
import Burden from '@/components/Burden.vue';
import Clock from "@/components/Clock.vue";

import ktbData from 'lancer-ktb-data'
import sotwData from '@massif/sotw-data'


export default {
	components: {
		VueMarkdownIt,
		ProgressBar,
		Burden,
		Clock,
	},
	inheritAttrs: true,
	props: {
		pilot: {
			type: Object,
			required: true,
		},
		clocks: {
			type: Array,
			required: true,
		},
	},
	data() {
		return {
			markdownHtml: true,
			burden: {},
		};
	},
	computed: {
    bonds() {
      return [...ktbData.bonds, ...sotwData.bonds]
    },
    pilotPortrait() {
      /*return `/pilots/${this.pilot.callsign.toUpperCase()}.webp`*/
      if (this.pilot.portrait)      
	      return `${this.pilot.portrait}`
      else
	      return `${this.pilot.cloud_portrait}`
    },
    /* mechPortrait() {
      /*return `/mechs/${this.pilot.callsign}.webp`
      if (this.mech.portrait)
        return `${this.mech.portrait}`
      else if (this.mech.cloud_portrait)
        return `${this.mech.cloud_portrait}`
      else
        return `https://d2c79xe1p61csc.cloudfront.net/frames/${this.mech.frame}.png`
    }, */
	},
  	created() {
    	this.getBond();
  	},
	methods: {
    	getBond() {
      	this.bond = this.bonds.find((obj) => {
        	return obj.id === this.pilot.bondId
      	})
    	},		
		getHistory(){
			if (this.pilot.history === "<p><br></p>"){
				return `<p> <h2> <h2>HISTORY</h2> <br> [ERR: REDACTED] </h2> </p>`
			}

			let response = "<p>"
			
			if (this.pilot.text_appearance !== ""){
				response += `<h2>APPEARANCE</h2> ${this.pilot.text_appearance} </hr>`;
			}

			if (this.pilot.history !== ""){
				response += `<h2>HISTORY</h2> ${this.pilot.history} </hr>`;
			}

			if (this.pilot.notes !== ""){
				response += `<h2>NOTES</h2> ${this.pilot.notes} </hr>`;
			}			

			response += "</p>"

			return response;
		},
		checkBurden(){
			if (this.pilot.burdens.length == 0) {
				return `BURDENS:<br> [ERR: NO BURDENS]`;
			}

			else {
				return `BURDENS:<br>`;
			}				
		},
		getBurden(id, name){
      		
			let burden = this.burdens.find((x) => x.id == id);
     		let response = burden.name
			
			/*
			let response = "<strong>" + this.burdens.title + "</strong>" +"</br>" + this.burdens.description + "</p>Progress: " + this.burden.progress + "/" + this.burden.segments
			*/

    		return response;			
		},
		brokenStatus(){
			if (this.pilot.isBroken === true) {
				return "Broken"
			}
			else {
				return "Status Nominal"
			}
		}
	},
};
</script>