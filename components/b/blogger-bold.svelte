<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/g/gvct26cye.css';
import '../../css/r/rw6gqgg_y.css';
import '../../css/n/n7an6bb3w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="gvct26cye"/><path class="rw6gqgg_y"/><path class="n7an6bb3w"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:blogger-bold" {...props}></Icon>
