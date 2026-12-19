<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/w/wx8ncpb0i.css';
import '../../css/b/bvaxygb-g.css';
import '../../css/r/rbvo06b-b.css';
import '../../css/v/vqsmv9b7t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="wx8ncpb0i"/><path class="bvaxygb-g"/><path class="rbvo06b-b"/><path class="vqsmv9b7t"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:slider-outline" {...props}></Icon>
