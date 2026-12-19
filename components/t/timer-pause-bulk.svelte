<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/h/hlu85ipeu.css';
import '../../css/q/qyntkabje.css';
import '../../css/s/sh05ysb6m.css';
import '../../css/c/cbaggik2b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="hlu85ipeu"/><path class="qyntkabje"/><path class="sh05ysb6m"/><path class="cbaggik2b"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:timer-pause-bulk" {...props}></Icon>
