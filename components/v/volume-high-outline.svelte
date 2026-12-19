<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/x/xuefgrbqu.css';
import '../../css/i/ijt2sfnip.css';
import '../../css/a/armlwsbhk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="xuefgrbqu"/><path class="ijt2sfnip"/><path class="armlwsbhk"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:volume-high-outline" {...props}></Icon>
