<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/l_sq-m28l.css';
import '../../css/d/d0d6oeb0u.css';
import '../../css/s/s_xrrabsf.css';
import '../../css/i/i4p91xdcw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="l_sq-m28l"/><path class="d0d6oeb0u"/><path class="s_xrrabsf"/><path class="i4p91xdcw"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:smart-home-twotone" {...props}></Icon>
