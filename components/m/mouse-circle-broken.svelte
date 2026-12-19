<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/h/hagf1_bsa.css';
import '../../css/f/fhlc-pbvp.css';
import '../../css/s/soeookbjd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="hagf1_bsa"/><path class="fhlc-pbvp"/><path class="soeookbjd"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:mouse-circle-broken" {...props}></Icon>
