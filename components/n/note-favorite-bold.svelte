<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/i/ibb0zbc2e.css';
import '../../css/j/jt__t-b3i.css';
import '../../css/d/derm-0biu.css';
import '../../css/u/uz4zxybxf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ibb0zbc2e"/><path class="jt__t-b3i"/><path class="derm-0biu"/><path class="uz4zxybxf"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:note-favorite-bold" {...props}></Icon>
