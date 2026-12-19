<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/a/a4tcqxmoo.css';
import '../../css/i/iosjdfbjc.css';
import '../../css/r/r_lgmcblp.css';
import '../../css/p/poli7pb9v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="a4tcqxmoo"/><path class="iosjdfbjc"/><path class="r_lgmcblp"/><path class="poli7pb9v"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:directbox-default-2-bulk" {...props}></Icon>
