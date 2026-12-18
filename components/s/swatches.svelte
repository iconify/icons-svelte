<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/j/j78w0m21j.css';
import '../../css/f/fldoe0pgz.css';
import '../../css/t/tm2jjrbfq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="j78w0m21j"/><path class="fldoe0pgz"/><circle class="tm2jjrbfq"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:swatches" {...props}></Icon>
