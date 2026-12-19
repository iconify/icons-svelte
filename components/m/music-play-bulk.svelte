<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/u/ua4bwub0m.css';
import '../../css/s/szffryn5b.css';
import '../../css/q/qs259nb6u.css';
import '../../css/c/c-6pe8beo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ua4bwub0m"/><path class="szffryn5b"/><path class="qs259nb6u"/><path class="c-6pe8beo"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:music-play-bulk" {...props}></Icon>
