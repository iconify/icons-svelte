<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/p/pd8wmlbhv.css';
import '../../css/l/l8ow0k_az.css';
import '../../css/l/l8igiv9ps.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="pd8wmlbhv"/><path class="l8ow0k_az"/><path class="l8igiv9ps"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:ticket-expired-twotone" {...props}></Icon>
