<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/e/ew6244cld.css';
import '../../css/e/eishpgbfq.css';
import '../../css/t/t08j5yq1u.css';
import '../../css/f/fxe_t0j1y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ew6244cld"/><path class="eishpgbfq"/><path class="t08j5yq1u"/><path class="fxe_t0j1y"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:send-square-outline" {...props}></Icon>
