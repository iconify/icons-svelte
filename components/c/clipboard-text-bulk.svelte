<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/i/i0v3-sbjh.css';
import '../../css/q/q01io_0oy.css';
import '../../css/g/ga476kbmy.css';
import '../../css/w/wj40qj2we.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="i0v3-sbjh"/><path class="q01io_0oy"/><path class="ga476kbmy"/><path class="wj40qj2we"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:clipboard-text-bulk" {...props}></Icon>
