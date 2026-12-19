<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/lbwn68bil.css';
import '../../css/w/w002iybxv.css';
import '../../css/c/cl_p_cb4k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="lbwn68bil"/><path class="w002iybxv"/><path class="cl_p_cb4k"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:bookmark-broken" {...props}></Icon>
