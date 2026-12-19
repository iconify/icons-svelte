<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/m/muh2glplc.css';
import '../../css/s/sg52v7nez.css';
import '../../css/c/cl9a4ewns.css';
import '../../css/p/pi4pvc2kr.css';
import '../../css/h/h142cv_cl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="muh2glplc"/><path class="sg52v7nez"/><path class="cl9a4ewns"/><path class="pi4pvc2kr"/><path class="h142cv_cl"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:calendar-circle-outline" {...props}></Icon>
