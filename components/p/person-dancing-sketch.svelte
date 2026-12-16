<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/i/iy2oxqbpg.css';
import '../../css/d/dexb08hpg.css';
import '../../css/c/cn6dgtdbs.css';
import '../../css/p/pjlqsvbpt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="iy2oxqbpg wm-k"/><path class="dexb08hpg wm-a"/><path class="cn6dgtdbs wm-k"/><path class="pjlqsvbpt wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:person-dancing-sketch" {...props}></Icon>
