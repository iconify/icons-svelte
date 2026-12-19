<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/y/yn20uws8d.css';
import '../../css/a/a3tfd01hq.css';
import '../../css/z/z4xsppcjo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="yn20uws8d"/><path class="a3tfd01hq"/><path class="z4xsppcjo"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:security-user-bulk" {...props}></Icon>
