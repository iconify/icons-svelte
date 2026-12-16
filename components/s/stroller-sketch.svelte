<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/w/w2jaaeb1z.css';
import '../../css/a/a09llgb0o.css';
import '../../css/u/u776a9bij.css';
import '../../css/e/edwmgwuup.css';
import '../../css/z/zk0cu5r_l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="w2jaaeb1z"/><path class="a09llgb0o wm-k"/><path class="u776a9bij wm-k"/><path class="edwmgwuup wm-a"/><path class="wm-k zk0cu5r_l"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:stroller-sketch" {...props}></Icon>
