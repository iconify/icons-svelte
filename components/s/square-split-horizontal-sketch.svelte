<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/e/ei6kt1b3d.css';
import '../../css/m/mr2_hxfmt.css';
import '../../css/a/ana_x0bbe.css';
import '../../css/t/ta-6m6tvb.css';
import '../../css/j/jxdfyv-di.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="ei6kt1b3d"/><path class="mr2_hxfmt wm-k"/><path class="ana_x0bbe wm-a"/><path class="ta-6m6tvb wm-k"/><path class="jxdfyv-di wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:square-split-horizontal-sketch" {...props}></Icon>
