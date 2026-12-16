<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/u/u9jbt0_9p.css';
import '../../css/b/b187fnbnn.css';
import '../../css/o/oy5wtnbkc.css';
import '../../css/e/e-m1i5bgg.css';
import '../../css/x/x64w0obso.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="u9jbt0_9p wm-k"/><path class="b187fnbnn wm-a"/><path class="oy5wtnbkc wm-shadow"/><path class="e-m1i5bgg wm-k"/><path class="wm-a x64w0obso"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:square-split-horizontal-engrave" {...props}></Icon>
