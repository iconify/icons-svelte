<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/z/zebz34q4w.css';
import '../../css/h/hbsntoz5a.css';
import '../../css/d/dgje39wvr.css';
import '../../css/g/g9nk91b7o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="wm-k zebz34q4w"/><path class="hbsntoz5a wm-a"/><path class="dgje39wvr wm-k"/><path class="g9nk91b7o wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:a-arrow-up-sketch" {...props}></Icon>
