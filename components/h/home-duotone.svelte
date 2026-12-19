<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/l/l3aynsrje.css';
import '../../css/w/wgc-bccfz.css';
import '../../css/x/xv7oy2bxh.css';
import '../../css/m/m07jkvyjb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="l3aynsrje"/><path class="wgc-bccfz"/></g><path class="xv7oy2bxh"/><path class="m07jkvyjb"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:home-duotone" {...props}></Icon>
