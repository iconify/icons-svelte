<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/i/i2xloxbob.css';
import '../../css/m/mtkxlnlck.css';
import '../../css/l/lvk83nb7b.css';
import '../../css/q/q2o9d176l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="i2xloxbob wm-k"/><path class="mtkxlnlck wm-shadow"/><path class="lvk83nb7b wm-k"/><path class="q2o9d176l wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:bed-double-engrave" {...props}></Icon>
