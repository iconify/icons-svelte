<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/m/muh2glplc.css';
import '../../css/p/pgiqjhbzh.css';
import '../../css/h/hp84pseen.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="muh2glplc"/><path class="pgiqjhbzh"/><path class="hp84pseen"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:augur-rep-outline" {...props}></Icon>
