<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/k/kjy54r3ax.css';
import '../../css/v/vumjxccaj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="kjy54r3ax"/><line x1="8.22" x2="8.59" y1="12.37" y2="14.08"/><line x1="17.03" x2="17.39" y1="10.5" y2="12.21"/><path class="vumjxccaj"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:slippery-road" {...props}></Icon>
