<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/u/ulbwtyt-s.css';
import '../../css/f/fhr_90i3h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ulbwtyt-s"/><path class="fhr_90i3h"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:direct-normal-broken" {...props}></Icon>
