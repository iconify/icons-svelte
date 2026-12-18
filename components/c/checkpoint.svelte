<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/g/gr5w17u0x.css';
import '../../css/w/wm5yxpbnx.css';
import '../../css/g/g-pi7-1oe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="gr5w17u0x"/><path class="wm5yxpbnx"/><line x1="11" x2="13" y1="14.5" y2="11.5"/><line x1="15.5" x2="17.5" y1="14.5" y2="11.5"/><line x1="5.75" x2="5.75" y1="10" y2="3.25"/><path class="g-pi7-1oe"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:checkpoint" {...props}></Icon>
