<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/w/wqgzq8blb.css';
import '../../css/c/cv2y5ubxy.css';
import '../../css/x/xepqi4brm.css';
import '../../css/x/x5s3xb9ga.css';
import '../../css/c/ck67o0bnj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="wm-k wqgzq8blb"/><path class="cv2y5ubxy wm-a"/><path class="wm-shadow xepqi4brm"/><path class="wm-k x5s3xb9ga"/><path class="ck67o0bnj wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:ladybug-engrave" {...props}></Icon>
