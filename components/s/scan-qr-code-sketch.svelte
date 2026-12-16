<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/a/a2_8v8ezx.css';
import '../../css/c/ciaqfachk.css';
import '../../css/l/l-yjot51s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="a2_8v8ezx wm-k"/><path class="ciaqfachk wm-k"/><path class="l-yjot51s wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:scan-qr-code-sketch" {...props}></Icon>
