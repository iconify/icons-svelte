<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/r/rzssnlc-y.css';
import '../../css/d/dg20agbgg.css';
import '../../css/y/y9ho3797w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="rzssnlc-y"/><path class="dg20agbgg"/><path class="y9ho3797w"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:play-add-bulk" {...props}></Icon>
