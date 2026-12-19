<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/m/mcwg0kv9p.css';
import '../../css/w/w5g8wcctw.css';
import '../../css/o/ofaiakbaq.css';
import '../../css/q/qsgt1tvoq.css';
import '../../css/p/p_6cfacgg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="mcwg0kv9p"/><path class="w5g8wcctw"/><path class="ofaiakbaq"/><path class="qsgt1tvoq"/><path class="p_6cfacgg"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:card-tick-outline" {...props}></Icon>
