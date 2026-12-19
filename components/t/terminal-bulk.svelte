<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/t/tj4ahacev.css';
import '../../css/w/w4tp09bko.css';
import '../../css/q/q5uxk04qw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="tj4ahacev"/><path class="w4tp09bko"/><path class="q5uxk04qw"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:terminal-bulk" {...props}></Icon>
