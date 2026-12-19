<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/l/lyhe2jbfr.css';
import '../../css/m/mh8g7abxm.css';
import '../../css/p/ppvziabfy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="lyhe2jbfr"/><path class="mh8g7abxm"/><path class="ppvziabfy"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:grid-7-bulk" {...props}></Icon>
