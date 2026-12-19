<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/u/umy8yc4ee.css';
import '../../css/w/w10b0abvg.css';
import '../../css/r/rop00yb1w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="umy8yc4ee"/><path class="w10b0abvg"/><path class="rop00yb1w"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:repeate-one" {...props}></Icon>
