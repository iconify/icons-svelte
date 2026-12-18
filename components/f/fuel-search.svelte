<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/w/w33cskbxl.css';
import '../../css/r/r6e5iwbpy.css';
import '../../css/o/oljnwz6pu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="w33cskbxl"/><rect class="r6e5iwbpy"/><path class="oljnwz6pu"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:fuel-search" {...props}></Icon>
