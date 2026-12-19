<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/w/w5s5gzzmg.css';
import '../../css/f/f6de6gbsb.css';
import '../../css/e/e37wywbky.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="w5s5gzzmg"/><path class="f6de6gbsb"/><path class="e37wywbky"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:forward-15-seconds-bold" {...props}></Icon>
