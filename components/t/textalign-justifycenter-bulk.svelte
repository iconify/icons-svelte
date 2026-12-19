<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/l/lve9hubbw.css';
import '../../css/m/mdqwtzkix.css';
import '../../css/p/p5yhjj79m.css';
import '../../css/t/tzlq30b-j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="lve9hubbw"/><path class="mdqwtzkix"/><path class="p5yhjj79m"/><path class="tzlq30b-j"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:textalign-justifycenter-bulk" {...props}></Icon>
