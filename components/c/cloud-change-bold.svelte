<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/h/hshlzvbpv.css';
import '../../css/d/dvm8o7vlr.css';
import '../../css/z/zopyfyb0b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="hshlzvbpv"/><path class="dvm8o7vlr"/><path class="zopyfyb0b"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:cloud-change-bold" {...props}></Icon>
