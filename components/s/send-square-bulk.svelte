<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/u/ur8eqnrlv.css';
import '../../css/z/zr7_3cbhf.css';
import '../../css/a/apbmuxbju.css';
import '../../css/r/rjvs7abbm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ur8eqnrlv"/><path clip-rule="evenodd" class="zr7_3cbhf"/><path clip-rule="evenodd" class="apbmuxbju"/><path clip-rule="evenodd" class="rjvs7abbm"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:send-square-bulk" {...props}></Icon>
