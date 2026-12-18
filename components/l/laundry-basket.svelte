<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/f/fjagah6me.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="fjagah6me"/><line x1="10" x2="14" y1="13.25" y2="13.25"/><line x1="8.5" x2="8.5" y1="16.5" y2="18"/><line x1="12" x2="12" y1="16.5" y2="18"/><line x1="15.5" x2="15.5" y1="16.5" y2="18"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:laundry-basket" {...props}></Icon>
