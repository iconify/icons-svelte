<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s9nmekbvz.css';
import '../../css/e/ee4z8vbyu.css';
import '../../css/k/ktcrl9b6v.css';
import '../../css/r/rbzq4bjzv.css';
import '../../css/i/i3k827btx.css';
import '../../css/g/gwywyia4e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="s9nmekbvz"><path class="ee4z8vbyu wm-deco"/><path class="ktcrl9b6v wm-deco"/><path class="rbzq4bjzv wm-deco"/><path class="i3k827btx wm-k"/><path class="gwywyia4e wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:tram-front-blueprint" {...props}></Icon>
