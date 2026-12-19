<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7fmnlb4r.css';
import '../../css/m/mmgh7ud6i.css';
import '../../css/k/ktwrf2bnf.css';
import '../../css/n/nbt4sebro.css';
import '../../css/r/rh-hgtbsk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="mmgh7ud6i"/><path class="ktwrf2bnf"/><path class="nbt4sebro"/><path class="rh-hgtbsk"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:flash-twotone" {...props}></Icon>
