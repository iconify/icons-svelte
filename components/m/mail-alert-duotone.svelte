<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/d/dygg35yxe.css';
import '../../css/l/lluzddczp.css';
import '../../css/r/rhstsgbkl.css';
import '../../css/g/gth98fb_g.css';
import '../../css/p/pcskw214t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="dygg35yxe"/><path class="lluzddczp"/><path class="rhstsgbkl"/><path class="gth98fb_g"/><path class="pcskw214t"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:mail-alert-duotone" {...props}></Icon>
