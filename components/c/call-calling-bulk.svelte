<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/e/elad3ybqp.css';
import '../../css/i/i7x-64p2x.css';
import '../../css/o/o18hzqbxf.css';
import '../../css/r/rh9cileug.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="elad3ybqp"/><path class="i7x-64p2x"/><path class="o18hzqbxf"/><path class="rh9cileug"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:call-calling-bulk" {...props}></Icon>
