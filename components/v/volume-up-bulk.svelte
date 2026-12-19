<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/p/pv0uxp7hh.css';
import '../../css/u/uetgp1ezq.css';
import '../../css/c/c5y7y5btm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="pv0uxp7hh"/><path class="uetgp1ezq"/><path class="c5y7y5btm"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:volume-up-bulk" {...props}></Icon>
