<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/s/sxxn-vbgt.css';
import '../../css/l/llc6mabsz.css';
import '../../css/o/ojea60bmv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="sxxn-vbgt"/><path class="llc6mabsz"/><circle class="ojea60bmv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:goat" {...props}></Icon>
