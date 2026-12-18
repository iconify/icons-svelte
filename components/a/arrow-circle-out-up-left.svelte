<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/w/wc7xyqbxd.css';
import '../../css/h/hh5zv9bsp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="wc7xyqbxd"/><line x1="13.5" x2="4" y1="13.5" y2="4"/><path class="hh5zv9bsp"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:arrow-circle-out-up-left" {...props}></Icon>
