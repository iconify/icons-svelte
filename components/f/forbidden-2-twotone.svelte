<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/i/ij3mhdcrd.css';
import '../../css/n/n52mgrb1s.css';
import '../../css/k/ktxcwbcso.css';
import '../../css/b/b4fi_4bhm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ij3mhdcrd"/><g class="n52mgrb1s"><path class="ktxcwbcso"/><path class="b4fi_4bhm"/></g></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:forbidden-2-twotone" {...props}></Icon>
