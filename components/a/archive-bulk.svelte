<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/s/sot6vkx7z.css';
import '../../css/r/r0irczb4c.css';
import '../../css/d/d0tdslk7b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="sot6vkx7z"/><path class="r0irczb4c"/><path class="d0tdslk7b"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:archive-bulk" {...props}></Icon>
