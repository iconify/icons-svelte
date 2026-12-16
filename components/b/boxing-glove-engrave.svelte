<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/a/a79ovi6qg.css';
import '../../css/c/c1qiqgbnp.css';
import '../../css/i/ixr6mvb1w.css';
import '../../css/a/abs7q3r7t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="a79ovi6qg wm-k"/><path class="c1qiqgbnp wm-shadow"/><path class="ixr6mvb1w wm-k"/><path class="abs7q3r7t wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:boxing-glove-engrave" {...props}></Icon>
