<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/r/r7qwa7byh.css';
import '../../css/i/icnfe0bxr.css';
import '../../css/f/factwua4m.css';
import '../../css/y/y1kk-nb7i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="r7qwa7byh"/><path class="icnfe0bxr"/><path class="factwua4m"/><path class="y1kk-nb7i"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:note-square-outline" {...props}></Icon>
