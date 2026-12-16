<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/m/mg596pbmj.css';
import '../../css/x/xye2tmthy.css';
import '../../css/s/svmuqybkv.css';
import '../../css/a/aryg9kbyv.css';
import '../../css/m/mhpdqyxhf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="mg596pbmj wm-k"/><path class="wm-a xye2tmthy"/><path class="svmuqybkv wm-shadow"/><path class="aryg9kbyv wm-k"/><path class="mhpdqyxhf wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:bring-to-front-engrave" {...props}></Icon>
