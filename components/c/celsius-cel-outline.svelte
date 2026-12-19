<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/x/xffin7tov.css';
import '../../css/j/jr858fbfr.css';
import '../../css/m/muh2glplc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="xffin7tov"/><path class="jr858fbfr"/><path class="muh2glplc"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:celsius-cel-outline" {...props}></Icon>
