<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/m/mk5abybpu.css';
import '../../css/o/oyy-mbc3e.css';
import '../../css/i/ixgjqvbdp.css';
import '../../css/l/lchi3kbkh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="mk5abybpu"/><path class="oyy-mbc3e"/><path class="ixgjqvbdp"/><path class="lchi3kbkh"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:brush-4-outline" {...props}></Icon>
