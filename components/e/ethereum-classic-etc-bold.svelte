<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/v/v36xsu3bw.css';
import '../../css/h/h6oe47bnc.css';
import '../../css/d/d1n9thrpc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="v36xsu3bw"/><path class="h6oe47bnc"/><path class="d1n9thrpc"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:ethereum-classic-etc-bold" {...props}></Icon>
