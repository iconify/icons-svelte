<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/b/bcms79cfq.css';
import '../../css/s/si1_z3rsm.css';
import '../../css/v/vnz5tbbff.css';
import '../../css/b/bvb0d3bvi.css';
import '../../css/z/zulcdtb_n.css';
import '../../css/z/z2f_2t7_o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="bcms79cfq"/><path class="si1_z3rsm"/><path class="vnz5tbbff"/><path class="bvb0d3bvi"/><path class="zulcdtb_n"/><circle class="z2f_2t7_o"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:piggy-bank" {...props}></Icon>
