<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/j/jkka-vwvt.css';
import '../../css/b/bv72su-ri.css';
import '../../css/m/m273tnxow.css';
import '../../css/m/mpodthx0n.css';
import '../../css/p/p_6q8xbkn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="jkka-vwvt"/><path class="bv72su-ri"/><path class="m273tnxow"/><path class="mpodthx0n"/><path class="p_6q8xbkn"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:list-start" {...props}></Icon>
