<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/e/e7xo8gndz.css';
import '../../css/w/w69cgzbgs.css';
import '../../css/s/s00eubbgr.css';
import '../../css/z/zptv1-b7g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="e7xo8gndz"/><path class="w69cgzbgs"/><path class="s00eubbgr"/><path class="zptv1-b7g"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:users" {...props}></Icon>
