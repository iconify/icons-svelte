<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7fmnlb4r.css';
import '../../css/j/jz3nvr0ik.css';
import '../../css/q/qulaiutta.css';
import '../../css/x/x0lpu-blb.css';
import '../../css/e/eu8gjlb8t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="jz3nvr0ik"/><path class="qulaiutta"/><path class="x0lpu-blb"/><path class="eu8gjlb8t"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:category-2" {...props}></Icon>
