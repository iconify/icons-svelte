<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/w/wdxvvrb1b.css';
import '../../css/n/n8jf6uv2z.css';
import '../../css/j/jz5zsxbnw.css';
import '../../css/l/lgl-uvbki.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="wdxvvrb1b"/><path class="n8jf6uv2z wm-k"/><path class="jz5zsxbnw wm-k"/><path class="lgl-uvbki wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:contact-round-sketch" {...props}></Icon>
