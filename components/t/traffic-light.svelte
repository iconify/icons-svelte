<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/v/v5-v_jb_j.css';
import '../../css/r/rp3p2ub1w.css';
import '../../css/l/le2izp4yr.css';
import '../../css/e/exweenbus.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="v5-v_jb_j"/><path class="rp3p2ub1w"/><path class="le2izp4yr"/><path class="exweenbus"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:traffic-light" {...props}></Icon>
