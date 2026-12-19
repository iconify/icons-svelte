<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7fmnlb4r.css';
import '../../css/j/jy8l1_brl.css';
import '../../css/p/pe15wn1er.css';
import '../../css/s/s-ny6jwbi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="jy8l1_brl"/><path class="pe15wn1er"/><path class="s-ny6jwbi"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:line-arrow-up-broken" {...props}></Icon>
