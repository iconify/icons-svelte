<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/b/bxnrejcyt.css';
import '../../css/t/tz4xxqbmv.css';
import '../../css/b/b_ei6zb_z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="bxnrejcyt"/><path class="tz4xxqbmv"/><path class="b_ei6zb_z"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:direct-notification-bulk" {...props}></Icon>
