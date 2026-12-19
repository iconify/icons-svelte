<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/a/a34xjux5s.css';
import '../../css/v/vpt20uzsm.css';
import '../../css/r/renigfb3f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="a34xjux5s"/><path class="vpt20uzsm"/><path class="renigfb3f"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:tag-user-bulk" {...props}></Icon>
