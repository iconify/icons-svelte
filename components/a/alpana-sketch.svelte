<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/i/iyb0o3t9c.css';
import '../../css/k/kqwrqn37g.css';
import '../../css/k/k_a2y7jsz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="iyb0o3t9c wm-k"/><path class="kqwrqn37g wm-a"/><path class="k_a2y7jsz wm-deco"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:alpana-sketch" {...props}></Icon>
