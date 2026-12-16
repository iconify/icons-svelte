<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/s/s69qlbe6h.css';
import '../../css/m/mdlc_tf_w.css';
import '../../css/v/v5wy4cz_j.css';
import '../../css/r/rg8tlxbym.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="s69qlbe6h"/><path class="mdlc_tf_w wm-a"/><path class="v5wy4cz_j wm-k"/><path class="rg8tlxbym wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:postcard-sketch" {...props}></Icon>
