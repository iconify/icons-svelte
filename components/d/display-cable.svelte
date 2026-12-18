<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/p/pjy2_uo1h.css';
import '../../css/z/zgt1prbul.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="pjy2_uo1h"/><rect class="zgt1prbul"/><line x1="9.5" x2="14.5" y1="11.5" y2="11.5"/><line x1="12" x2="12" y1="15" y2="21"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:display-cable" {...props}></Icon>
