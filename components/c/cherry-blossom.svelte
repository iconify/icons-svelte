<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/l6g_bpbss.css';
import '../../css/r/rdrr-lb6b.css';
import '../../css/l/lq_i5tsle.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="l6g_bpbss"/><circle class="rdrr-lb6b"/><path class="lq_i5tsle"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:cherry-blossom" {...props}></Icon>
