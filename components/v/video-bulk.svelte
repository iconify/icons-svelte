<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/j/j24eqbthi.css';
import '../../css/l/lgyen-bjj.css';
import '../../css/c/cpe3uybix.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="j24eqbthi"/><path class="lgyen-bjj"/><path class="cpe3uybix"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:video-bulk" {...props}></Icon>
