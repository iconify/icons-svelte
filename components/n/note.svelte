<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/m/m2q5b8bds.css';
import '../../css/r/ry34b0v8g.css';
import '../../css/a/a8wk8_btb.css';
import '../../css/n/n4fpe_2_v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="m2q5b8bds"/><path class="ry34b0v8g"/><path class="a8wk8_btb"/><path class="n4fpe_2_v"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:note" {...props}></Icon>
