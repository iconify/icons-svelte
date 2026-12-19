<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/u/ummrpi3_i.css';
import '../../css/g/g13khiwoj.css';
import '../../css/f/f4fp51b6k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ummrpi3_i"/><path class="g13khiwoj"/><path class="f4fp51b6k"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:wing-wing-bold" {...props}></Icon>
