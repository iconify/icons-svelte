<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/l/lfcfs3bxh.css';
import '../../css/p/p__hmlbrf.css';
import '../../css/h/hakf8v83k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="lfcfs3bxh"/><path class="p__hmlbrf"/><path class="hakf8v83k"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:camera-outline" {...props}></Icon>
