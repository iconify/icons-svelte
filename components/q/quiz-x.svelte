<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/u/uru0ifjob.css';
import '../../css/f/fdbog6bua.css';
import '../../css/q/qlwg0ojds.css';
import '../../css/r/rzpg6dbgo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="uru0ifjob"/><path class="fdbog6bua"/><circle class="qlwg0ojds"/><line x1="14" x2="17.5" y1="8" y2="8"/><path class="rzpg6dbgo"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:quiz-x" {...props}></Icon>
