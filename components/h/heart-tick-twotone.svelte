<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/k/krmq4qhxe.css';
import '../../css/b/bfvya0bpg.css';
import '../../css/a/ate350gsr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="krmq4qhxe"/><path class="bfvya0bpg"/><path class="ate350gsr"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:heart-tick-twotone" {...props}></Icon>
