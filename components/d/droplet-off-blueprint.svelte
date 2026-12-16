<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s9nmekbvz.css';
import '../../css/a/a92mxccrf.css';
import '../../css/n/nip8kwy2i.css';
import '../../css/l/lms788e_a.css';
import '../../css/b/b83hx2bbd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="s9nmekbvz"><path class="a92mxccrf wm-deco"/><path class="nip8kwy2i wm-deco"/><path class="lms788e_a wm-k"/><path class="b83hx2bbd wm-s"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:droplet-off-blueprint" {...props}></Icon>
