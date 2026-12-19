<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/lzgd4ck7u.css';
import '../../css/i/i8qv5acvc.css';
import '../../css/v/vg0q3gbwl.css';
import '../../css/y/yg8iqfbjv.css';
import '../../css/z/z-tmt_byv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="lzgd4ck7u"/><path class="i8qv5acvc"/><path class="vg0q3gbwl"/><path class="yg8iqfbjv"/><path class="z-tmt_byv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:quote-down-circle-broken" {...props}></Icon>
