<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/i/ii81l0b8h.css';
import '../../css/i/ipn5ckbgh.css';
import '../../css/r/r-n9oq4cm.css';
import '../../css/z/z0gn5jy0j.css';
import '../../css/x/xot_ambly.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="ii81l0b8h wm-k"/><path class="ipn5ckbgh wm-a"/><path class="r-n9oq4cm wm-k"/><path class="wm-a z0gn5jy0j"/><path class="wm-s xot_ambly"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:roller-coaster-sketch" {...props}></Icon>
