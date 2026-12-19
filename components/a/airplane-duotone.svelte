<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/r/r4essl74e.css';
import '../../css/h/hxluxzbgz.css';
import '../../css/l/l0n2uzrbv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="r4essl74e"/><path class="hxluxzbgz"/></g><path class="l0n2uzrbv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:airplane-duotone" {...props}></Icon>
