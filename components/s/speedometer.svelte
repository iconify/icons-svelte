<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7fmnlb4r.css';
import '../../css/g/geqqo027j.css';
import '../../css/m/mhd7egbrb.css';
import '../../css/a/a-e7nm5ri.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="geqqo027j"/><path class="mhd7egbrb"/><path class="a-e7nm5ri"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:speedometer" {...props}></Icon>
