<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/z/z4br8xb0f.css';
import '../../css/h/hmfd8x-gm.css';
import '../../css/w/wslge3bhe.css';
import '../../css/m/mvt8f8l_a.css';
import '../../css/d/dolhhmbhh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="wm-k z4br8xb0f"/><path class="hmfd8x-gm wm-a"/><path class="wm-shadow wslge3bhe"/><path class="mvt8f8l_a wm-k"/><path class="dolhhmbhh wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:whistle-engrave" {...props}></Icon>
