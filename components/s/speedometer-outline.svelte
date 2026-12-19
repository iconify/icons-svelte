<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/u/uys4n6buq.css';
import '../../css/n/nkqgr5t4b.css';
import '../../css/p/pbcadnbiu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="uys4n6buq"/><path class="nkqgr5t4b"/><path class="pbcadnbiu"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:speedometer-outline" {...props}></Icon>
