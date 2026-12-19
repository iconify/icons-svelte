<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7fmnlb4r.css';
import '../../css/a/a_3o88bxn.css';
import '../../css/j/jl2tn1bar.css';
import '../../css/l/lkli-dbel.css';
import '../../css/w/wac5fmx9p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="a_3o88bxn"/><path class="jl2tn1bar"/><path class="lkli-dbel"/><path class="wac5fmx9p"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:money-3" {...props}></Icon>
