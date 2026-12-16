<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/c/cc-hphb1z.css';
import '../../css/o/ocasc2bqq.css';
import '../../css/e/e34cknefd.css';
import '../../css/z/z29rnxqgv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="cc-hphb1z wm-k"/><path class="ocasc2bqq wm-a"/><path class="e34cknefd wm-k"/><path class="wm-a z29rnxqgv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:surfboard-sketch" {...props}></Icon>
