<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/i/iqmuvabvn.css';
import '../../css/c/cearpacqb.css';
import '../../css/p/psyt03b2i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="iqmuvabvn"/><path class="cearpacqb"/><path class="psyt03b2i"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:3square-outline" {...props}></Icon>
