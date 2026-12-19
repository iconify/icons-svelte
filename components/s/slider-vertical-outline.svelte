<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/h/hnrkcmc5f.css';
import '../../css/s/sbc391b3t.css';
import '../../css/r/rmw7b2b5c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="hnrkcmc5f"/><path class="sbc391b3t"/><path class="rmw7b2b5c"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:slider-vertical-outline" {...props}></Icon>
