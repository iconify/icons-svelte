<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7fmnlb4r.css';
import '../../css/j/j177pubnz.css';
import '../../css/n/n8ne26bfb.css';
import '../../css/w/wvw09ac4m.css';
import '../../css/f/f51t-95hr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="j177pubnz"/><path class="n8ne26bfb"/><path class="wvw09ac4m"/><path class="f51t-95hr"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:binance-usd-busd" {...props}></Icon>
