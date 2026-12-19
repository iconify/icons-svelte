<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/h/hhxdcdc6j.css';
import '../../css/h/hyplvs3-r.css';
import '../../css/w/w56up-b0j.css';
import '../../css/z/zj3a4pw1i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="hhxdcdc6j"/><path class="hyplvs3-r"/><path class="w56up-b0j"/><path class="zj3a4pw1i"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:story-bold" {...props}></Icon>
