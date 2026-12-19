<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/e/e4huvq9ck.css';
import '../../css/x/x5y6yyamt.css';
import '../../css/a/ah935ssfl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="e4huvq9ck"/><path class="x5y6yyamt"/><path class="ah935ssfl"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:flash-slash-bold" {...props}></Icon>
