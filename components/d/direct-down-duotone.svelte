<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/r/r1n3_7bgz.css';
import '../../css/i/i21b_0bfz.css';
import '../../css/q/qlqawwb_p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="r1n3_7bgz"/><path class="i21b_0bfz"/></g><path class="qlqawwb_p"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:direct-down-duotone" {...props}></Icon>
