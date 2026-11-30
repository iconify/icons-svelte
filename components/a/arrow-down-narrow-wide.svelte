<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/j/jl6z83j5x.css';
import '../../css/f/fxwrtzuep.css';
import '../../css/h/hq66rvvmt.css';
import '../../css/m/m3koyfgfl.css';
import '../../css/g/g9c4ykb9u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="jl6z83j5x"/><path class="fxwrtzuep"/><path class="hq66rvvmt"/><path class="m3koyfgfl"/><path class="g9c4ykb9u"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:arrow-down-narrow-wide" {...props}></Icon>
