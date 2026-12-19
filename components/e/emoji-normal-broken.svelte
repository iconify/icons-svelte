<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/s/swhxccbhb.css';
import '../../css/w/wi5fx_brh.css';
import '../../css/c/cd1z8-b3i.css';
import '../../css/t/tocm8-b6b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="swhxccbhb"/><path class="wi5fx_brh"/><path class="cd1z8-b3i"/><path class="tocm8-b6b"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:emoji-normal-broken" {...props}></Icon>
