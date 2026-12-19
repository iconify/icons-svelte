<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/m/mzq5kjdux.css';
import '../../css/o/otwu5comp.css';
import '../../css/v/vuyq2d-kp.css';
import '../../css/e/ew6244cld.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="mzq5kjdux"/><path class="otwu5comp"/><path class="vuyq2d-kp"/><path class="ew6244cld"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:wifi-square-outline" {...props}></Icon>
