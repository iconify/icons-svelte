<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/p/prx551bsr.css';
import '../../css/m/ml5_x3arc.css';
import '../../css/u/ux5uo508u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="prx551bsr"/><path class="ml5_x3arc"/><path class="ux5uo508u"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:user-check-2" {...props}></Icon>
