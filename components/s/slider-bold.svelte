<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/j/j6xr65zdt.css';
import '../../css/d/dm0cwzbmb.css';
import '../../css/n/n6rvhxnwc.css';
import '../../css/h/haiqryniw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="j6xr65zdt"/><path class="dm0cwzbmb"/><path class="n6rvhxnwc"/><path class="haiqryniw"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:slider-bold" {...props}></Icon>
