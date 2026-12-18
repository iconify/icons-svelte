<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/y/yfcf7rb0f.css';
import '../../css/f/fwyrihb-e.css';
import '../../css/d/dmt2y7bjw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="yfcf7rb0f"/><path class="fwyrihb-e"/><path class="dmt2y7bjw"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:fog" {...props}></Icon>
