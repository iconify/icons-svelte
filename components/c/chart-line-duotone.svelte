<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/w/w7ev3oimy.css';
import '../../css/r/rsbri-l5s.css';
import '../../css/v/vajax-0mf.css';
import '../../css/e/e1jav8bye.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="w7ev3oimy"/><path class="rsbri-l5s"/><path class="vajax-0mf"/><path class="e1jav8bye"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:chart-line-duotone" {...props}></Icon>
