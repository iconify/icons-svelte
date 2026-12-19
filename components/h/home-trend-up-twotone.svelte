<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/m/m-c6nlbiz.css';
import '../../css/n/n52mgrb1s.css';
import '../../css/e/e8b7dcclo.css';
import '../../css/r/rfg9sihol.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="m-c6nlbiz"/><g class="n52mgrb1s"><path class="e8b7dcclo"/><path class="rfg9sihol"/></g></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:home-trend-up-twotone" {...props}></Icon>
