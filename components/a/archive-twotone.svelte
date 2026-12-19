<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/v/vuh9-g83d.css';
import '../../css/q/qwo_2ccds.css';
import '../../css/m/mn1iivbdk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="vuh9-g83d"/><path class="qwo_2ccds"/><path class="mn1iivbdk"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:archive-twotone" {...props}></Icon>
