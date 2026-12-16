<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/s/sz0q9bvzi.css';
import '../../css/p/pm76dab1e.css';
import '../../css/z/z9m8cbcbl.css';
import '../../css/f/fxw2h8mqu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="sz0q9bvzi wm-a"/><path class="pm76dab1e wm-a"/><path class="wm-k z9m8cbcbl"/><path class="fxw2h8mqu wm-k"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:chart-network-sketch" {...props}></Icon>
