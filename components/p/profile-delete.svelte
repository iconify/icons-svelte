<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/lm76fpb1n.css';
import '../../css/u/uskb92bsy.css';
import '../../css/g/g_t1v2brr.css';
import '../../css/w/whainbbuj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="lm76fpb1n"/><path class="uskb92bsy"/><path class="g_t1v2brr"/><path class="whainbbuj"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:profile-delete" {...props}></Icon>
