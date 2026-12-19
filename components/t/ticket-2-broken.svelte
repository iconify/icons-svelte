<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/x/xj_rm1i2c.css';
import '../../css/u/u-swucced.css';
import '../../css/c/cglpky5rh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="xj_rm1i2c"/><path class="u-swucced"/><path class="cglpky5rh"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:ticket-2-broken" {...props}></Icon>
