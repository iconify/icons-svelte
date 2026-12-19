<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7fmnlb4r.css';
import '../../css/t/t2d9j4nse.css';
import '../../css/w/we_cc5brk.css';
import '../../css/w/wc-mkpb2s.css';
import '../../css/e/e30xllb_d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="t2d9j4nse"/><path class="we_cc5brk"/><path class="wc-mkpb2s"/><path class="e30xllb_d"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:cloud-notif-broken" {...props}></Icon>
