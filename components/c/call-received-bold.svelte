<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/f/f8cqnjbhh.css';
import '../../css/x/x1ulq7zja.css';
import '../../css/r/rh9cileug.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="f8cqnjbhh"/><path class="x1ulq7zja"/><path class="rh9cileug"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:call-received-bold" {...props}></Icon>
