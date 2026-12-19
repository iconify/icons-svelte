<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/i/i4z060bjw.css';
import '../../css/o/o1aed4nvx.css';
import '../../css/z/zba2wubhr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="i4z060bjw"/><path class="o1aed4nvx"/><path class="zba2wubhr"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:forbidden-2-outline" {...props}></Icon>
