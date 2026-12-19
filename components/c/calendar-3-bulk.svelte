<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/m/mv6x7kkdn.css';
import '../../css/u/u2qjvub3w.css';
import '../../css/f/fywerktmz.css';
import '../../css/g/gfj0f2b2z.css';
import '../../css/r/rjuq8kb2g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path clip-rule="evenodd" class="mv6x7kkdn"/><path clip-rule="evenodd" class="u2qjvub3w"/><path class="fywerktmz"/><path class="gfj0f2b2z"/><path class="rjuq8kb2g"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:calendar-3-bulk" {...props}></Icon>
