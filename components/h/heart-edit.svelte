<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/o/oeof9sb3t.css';
import '../../css/v/vdcnohbxs.css';
import '../../css/f/fq65xjtvo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="oeof9sb3t"/><path class="vdcnohbxs"/><path class="fq65xjtvo"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:heart-edit" {...props}></Icon>
