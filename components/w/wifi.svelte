<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/z/zjf_wfbgt.css';
import '../../css/u/u0xjm1b3d.css';
import '../../css/j/jo6pj7bdp.css';
import '../../css/g/g_2rfpaoz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="zjf_wfbgt"/><path class="u0xjm1b3d"/><path class="jo6pj7bdp"/><path class="g_2rfpaoz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:wifi" {...props}></Icon>
