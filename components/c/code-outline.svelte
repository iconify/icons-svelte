<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/g/g22gxbcmt.css';
import '../../css/k/kfz6bsbkb.css';
import '../../css/e/ew6244cld.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="g22gxbcmt"/><path class="kfz6bsbkb"/><path class="ew6244cld"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:code-outline" {...props}></Icon>
