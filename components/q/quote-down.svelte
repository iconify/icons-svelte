<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/w/wxdzdlbgb.css';
import '../../css/m/mp7wzum8k.css';
import '../../css/g/gcmb4cchy.css';
import '../../css/f/f-wl0qbaw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="wxdzdlbgb"/><path class="mp7wzum8k"/><path class="gcmb4cchy"/><path class="f-wl0qbaw"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:quote-down" {...props}></Icon>
