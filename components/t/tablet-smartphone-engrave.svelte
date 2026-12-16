<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/q/qx0cr8bab.css';
import '../../css/q/qvsyyfbps.css';
import '../../css/j/j61kmeozn.css';
import '../../css/p/pxgrn4llj.css';
import '../../css/c/c-ir_abyp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="qx0cr8bab wm-k"/><path class="qvsyyfbps wm-a"/><path class="j61kmeozn wm-shadow"/><path class="pxgrn4llj wm-k"/><path class="c-ir_abyp wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:tablet-smartphone-engrave" {...props}></Icon>
