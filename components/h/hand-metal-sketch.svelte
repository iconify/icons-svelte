<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/z/z6y19e7xv.css';
import '../../css/r/rosaw-hdg.css';
import '../../css/l/lrqq_i0lz.css';
import '../../css/i/ipr6hnbpt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="z6y19e7xv"/><path class="rosaw-hdg wm-a"/><path class="lrqq_i0lz wm-k"/><path class="ipr6hnbpt wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:hand-metal-sketch" {...props}></Icon>
