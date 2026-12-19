<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/g/gugq_vbkd.css';
import '../../css/w/wvf7wcb6h.css';
import '../../css/a/a-v36ng-d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="gugq_vbkd"/><path class="wvf7wcb6h"/><path class="a-v36ng-d"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:slider-vertical" {...props}></Icon>
