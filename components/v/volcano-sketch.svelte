<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/r/rw3qo-b3h.css';
import '../../css/n/n6fd3m1eb.css';
import '../../css/g/gcauri6me.css';
import '../../css/r/rh2-kvpyq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="rw3qo-b3h"/><path class="n6fd3m1eb wm-k"/><path class="gcauri6me wm-k"/><path class="rh2-kvpyq wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:volcano-sketch" {...props}></Icon>
