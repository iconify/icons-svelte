<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/c/c4p-t_b3m.css';
import '../../css/r/r3_gzsbgd.css';
import '../../css/b/bf33elb2c.css';
import '../../css/f/fst75ib6y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="c4p-t_b3m"/><path class="r3_gzsbgd"/><path class="bf33elb2c"/><path class="fst75ib6y"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:bag-tick-2-bulk" {...props}></Icon>
