<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/y/yuh4s2bik.css';
import '../../css/m/mzq5kjdux.css';
import '../../css/v/vww6wcb0n.css';
import '../../css/v/vuyq2d-kp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="yuh4s2bik"/><path class="mzq5kjdux"/><path class="vww6wcb0n"/><path class="vuyq2d-kp"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:wifi-square-bulk" {...props}></Icon>
