<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/c/cilxpwbyj.css';
import '../../css/w/w80h16b1t.css';
import '../../css/r/rv5s6abpk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="cilxpwbyj"/><path class="w80h16b1t"/><path class="rv5s6abpk"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:mouse-outline" {...props}></Icon>
