<script setup>
import { onBeforeUnmount, ref } from 'vue'

// an i in a circle, saying a little more when it's pointed at or tabbed to
defineProps({
	text: { type: String, required: true }
})

const tip = ref(null)
const bubble = ref(null)
const place = ref({})

// placed against the window, so a step that's folding (and clips what's in it) can't cut it off,
// and kept inside it, below the i or above it if there's no room
function show() {
	const at = tip.value.getBoundingClientRect()
	const { offsetWidth: width, offsetHeight: height } = bubble.value
	const left = Math.max(8, Math.min(at.left - 8, window.innerWidth - width - 8))
	const below = at.bottom + 6
	const top = below + height > window.innerHeight - 8 ? at.top - 6 - height : below
	place.value = { left: `${left}px`, top: `${Math.max(8, top)}px` }
}

// it follows the i if the settings scroll while it's showing
function open() {
	show()
	window.addEventListener('scroll', show, true)
}

function close() {
	window.removeEventListener('scroll', show, true)
}

onBeforeUnmount(close)
</script>

<template>
	<span ref="tip" class="tip" tabindex="0" role="img" :aria-label="text" @mouseenter="open" @focus="open" @mouseleave="close" @blur="close">
		<span aria-hidden="true">i</span>
		<span ref="bubble" class="bubble" :style="place" aria-hidden="true">{{ text }}</span>
	</span>
</template>

<style scoped>
.tip {
	position: relative;
	display: inline-grid;
	place-items: center;
	width: 15px;
	height: 15px;
	margin-left: 5px;
	border: 1px solid var(--text-soft);
	border-radius: 50%;
	color: var(--text-soft);
	font-size: 10px;
	font-weight: 600;
	line-height: 1;
	vertical-align: 1px;
	cursor: help;
}

.bubble {
	position: fixed;
	z-index: 10;
	top: 0;
	left: 0;
	width: max-content;
	max-width: 240px;
	padding: 6px 9px;
	background: var(--text);
	border-radius: 6px;
	color: var(--background);
	font-size: 12px;
	font-style: normal;
	font-weight: 400;
	line-height: 1.4;
	opacity: 0;
	pointer-events: none;
	transform: translateY(-3px);
	transition: opacity 0.15s, transform 0.15s;
}

.tip:hover .bubble,
.tip:focus-visible .bubble {
	opacity: 1;
	transform: none;
}
</style>
