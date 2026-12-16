<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/a/aosxknbnb.css';
import '../../css/n/n8r5m9mrv.css';
import '../../css/z/zokycqbtb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="aosxknbnb wm-a"/><path class="n8r5m9mrv wm-k"/><path class="wm-a zokycqbtb"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:walkie-talkie-sketch" {...props}></Icon>
