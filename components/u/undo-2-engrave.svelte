<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/q/qdzyk3vjf.css';
import '../../css/h/h1-te9bba.css';
import '../../css/w/wearzwbng.css';
import '../../css/c/clgc6ubkd.css';
import '../../css/d/dm7a_cc_g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="qdzyk3vjf wm-k"/><path class="h1-te9bba wm-a"/><path class="wearzwbng wm-shadow"/><path class="clgc6ubkd wm-k"/><path class="dm7a_cc_g wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:undo-2-engrave" {...props}></Icon>
