<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/b/blynrkbcr.css';
import '../../css/w/wdz0exblv.css';
import '../../css/d/dmnwtybho.css';
import '../../css/j/jkpt-f00q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="blynrkbcr"/><path class="wdz0exblv"/><path class="dmnwtybho"/><path class="jkpt-f00q"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:convertshape-twotone" {...props}></Icon>
