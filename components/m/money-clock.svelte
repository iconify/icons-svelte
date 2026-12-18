<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/e/e0y-u0byc.css';
import '../../css/m/m8zyuwz4s.css';
import '../../css/h/h7wqe9wcf.css';
import '../../css/v/vth2ff_wg.css';
import '../../css/z/za85lxbfr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="e0y-u0byc"/><path class="m8zyuwz4s"/><path class="h7wqe9wcf"/><path class="vth2ff_wg"/><path class="za85lxbfr"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:money-clock" {...props}></Icon>
