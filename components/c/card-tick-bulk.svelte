<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/c/c339gnbrr.css';
import '../../css/m/mkrn8lbjm.css';
import '../../css/f/fnj_yg9fb.css';
import '../../css/m/mn373wb9e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="c339gnbrr"/><path class="mkrn8lbjm"/><path class="fnj_yg9fb"/><path class="mn373wb9e"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:card-tick-bulk" {...props}></Icon>
