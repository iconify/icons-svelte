<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/o/o4wmfpy-e.css';
import '../../css/c/c5lyhc1an.css';
import '../../css/w/we0b6jb_h.css';
import '../../css/i/ils9q-i1r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="o4wmfpy-e"/><path class="c5lyhc1an wm-a"/><path class="we0b6jb_h wm-k"/><path class="ils9q-i1r wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:chart-treemap-sketch" {...props}></Icon>
