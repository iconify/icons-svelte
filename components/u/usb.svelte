<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dkv48acbf.css';
import '../../css/i/iq695i6ax.css';
import '../../css/q/q16sxobld.css';
import '../../css/w/wb3c7x6fa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dkv48acbf"><path class="iq695i6ax"/><path class="q16sxobld"/><path class="wb3c7x6fa wm-deco"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-kawaii:usb" {...props}></Icon>
