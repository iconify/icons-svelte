<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/j/jlff1nrkb.css';
import '../../css/z/zi_rtix3b.css';
import '../../css/s/sl-ue2blc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="jlff1nrkb"/><line x1="12" x2="12" y1="9.85" y2="13"/><rect class="zi_rtix3b"/><path class="sl-ue2blc"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:edge-computing" {...props}></Icon>
