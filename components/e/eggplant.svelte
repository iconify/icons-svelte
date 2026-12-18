<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/x/x1ob6mbwy.css';
import '../../css/l/l8mf0bcpz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="x1ob6mbwy"/><path class="l8mf0bcpz"/><line x1="17.41" x2="19.07" y1="5.47" y2="3.1"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:eggplant" {...props}></Icon>
