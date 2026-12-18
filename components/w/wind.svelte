<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/y/ymy7-45am.css';
import '../../css/p/p5u8wwbaa.css';
import '../../css/m/m5unfsofg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ymy7-45am"/><path class="p5u8wwbaa"/><path class="m5unfsofg"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:wind" {...props}></Icon>
