<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/s/s8dixqbuw.css';
import '../../css/d/dk71nilir.css';
import '../../css/m/muh2glplc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="s8dixqbuw"/><path class="dk71nilir"/><path class="muh2glplc"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:dollar-circle-outline" {...props}></Icon>
