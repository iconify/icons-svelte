<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/j/jl6z83j5x.css';
import '../../css/f/fxwrtzuep.css';
import '../../css/x/xfg36gt0g.css';
import '../../css/m/m3koyfgfl.css';
import '../../css/s/s--3ooryn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="jl6z83j5x"/><path class="fxwrtzuep"/><path class="xfg36gt0g"/><path class="m3koyfgfl"/><path class="s--3ooryn"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:sort-desc" {...props}></Icon>
