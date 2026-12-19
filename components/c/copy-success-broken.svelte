<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/a/a6ml_w6ex.css';
import '../../css/w/waawfgbch.css';
import '../../css/t/twtcwdbwm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="a6ml_w6ex"/><path class="waawfgbch"/><path class="twtcwdbwm"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:copy-success-broken" {...props}></Icon>
