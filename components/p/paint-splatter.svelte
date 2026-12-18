<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/g/gsljs4bjq.css';
import '../../css/l/l5ajex2ph.css';
import '../../css/o/ozul86ofh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="gsljs4bjq"/><circle class="l5ajex2ph"/><circle class="ozul86ofh"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:paint-splatter" {...props}></Icon>
