<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jx0p4fbya.css';
import '../../css/x/xws5h1bsj.css';
import '../../css/l/lgjxgacqa.css';
import '../../css/r/r4j_ydx3f.css';
import '../../css/m/mvvcrkavd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="xws5h1bsj"/><path class="lgjxgacqa"/><path class="r4j_ydx3f"/><path class="mvvcrkavd"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:like-dislike-broken" {...props}></Icon>
