<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/h/hh745wkyo.css';
import '../../css/d/df3xwubco.css';
import '../../css/s/s9zfpkblt.css';
import '../../css/t/tug5nwbmc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="hh745wkyo wm-k"/><path class="df3xwubco wm-a"/><path class="s9zfpkblt wm-k"/><path class="tug5nwbmc wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:person-walking-sketch" {...props}></Icon>
