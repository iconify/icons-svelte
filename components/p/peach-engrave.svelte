<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tczw_hbsg.css';
import '../../css/j/j0xsqqb6z.css';
import '../../css/x/xb-38_-2l.css';
import '../../css/m/mqkdpt3im.css';
import '../../css/m/mrbjajj3q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="j0xsqqb6z"/><path class="wm-shadow xb-38_-2l"/><path class="mqkdpt3im"/><path class="mrbjajj3q"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:peach-engrave" {...props}></Icon>
