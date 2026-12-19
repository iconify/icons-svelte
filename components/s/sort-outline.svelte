<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/r/rz4hnef2i.css';
import '../../css/q/qcu6sccni.css';
import '../../css/b/bsr8fls5p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="rz4hnef2i"/><path class="qcu6sccni"/><path class="bsr8fls5p"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:sort-outline" {...props}></Icon>
