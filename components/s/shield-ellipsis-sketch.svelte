<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/c/c9fxj5l-c.css';
import '../../css/x/x5eb8q7zb.css';
import '../../css/p/ppc7f-b1t.css';
import '../../css/i/i90orrbwv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="c9fxj5l-c"/><path class="wm-k x5eb8q7zb"/><path class="ppc7f-b1t wm-k"/><path class="i90orrbwv wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:shield-ellipsis-sketch" {...props}></Icon>
