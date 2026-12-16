<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s9nmekbvz.css';
import '../../css/n/njvgg9mnp.css';
import '../../css/r/rhnsbwb-m.css';
import '../../css/n/nwncmym7l.css';
import '../../css/p/pq30tmucm.css';
import '../../css/w/wfkhky_vc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="s9nmekbvz"><path class="njvgg9mnp wm-deco"/><path class="rhnsbwb-m wm-deco"/><path class="nwncmym7l wm-k"/><path class="pq30tmucm wm-s"/><path class="wfkhky_vc wm-k"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:ticket-check-blueprint" {...props}></Icon>
