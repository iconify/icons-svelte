<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/n/nk-0bubxt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="nk-0bubxt"/><line x1="6.75" x2="6.25" y1="8.5" y2="4"/><line x1="17.25" x2="17.75" y1="8.5" y2="4"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:bra" {...props}></Icon>
