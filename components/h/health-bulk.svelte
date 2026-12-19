<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/r/rukdrgscr.css';
import '../../css/w/wuhgv8bir.css';
import '../../css/r/r7nza1b3q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="rukdrgscr"/><path class="wuhgv8bir"/><path class="r7nza1b3q"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:health-bulk" {...props}></Icon>
