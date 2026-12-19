<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/d/dm7cc29ov.css';
import '../../css/r/rzssnlc-y.css';
import '../../css/d/dg20agbgg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="dm7cc29ov"/><path class="rzssnlc-y"/><path class="dg20agbgg"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:play-remove-bulk" {...props}></Icon>
