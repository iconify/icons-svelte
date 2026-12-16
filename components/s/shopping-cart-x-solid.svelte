<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n1lsf0bnc.css';
import '../../css/r/rmjh9_cmy.css';
import '../../css/f/fd45p8brd.css';
import '../../css/n/nkp-eeb4l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="n1lsf0bnc"><path class="rmjh9_cmy"/><path class="fd45p8brd wm-a"/><path class="nkp-eeb4l wm-s"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:shopping-cart-x-solid" {...props}></Icon>
