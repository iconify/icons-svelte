<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/h/husfncb-r.css';
import '../../css/a/anvpnzbjx.css';
import '../../css/z/zpxju1l1l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="husfncb-r"/><path class="anvpnzbjx wm-shadow"/><path class="zpxju1l1l"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:signal-zero-engrave" {...props}></Icon>
