<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/f/f0j8w6bid.css';
import '../../css/n/nyirrqbpz.css';
import '../../css/h/h92zogb-d.css';
import '../../css/m/m3bw9tbaa.css';
import '../../css/o/oqj7czs9o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="f0j8w6bid wm-k"/><path class="nyirrqbpz wm-a"/><path class="h92zogb-d wm-shadow"/><path class="m3bw9tbaa wm-k"/><path class="oqj7czs9o wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:french-fries-engrave" {...props}></Icon>
