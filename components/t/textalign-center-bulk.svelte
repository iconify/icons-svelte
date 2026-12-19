<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/l/lve9hubbw.css';
import '../../css/c/cg_s3jb-r.css';
import '../../css/p/p5yhjj79m.css';
import '../../css/f/fqo4_xbmx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="lve9hubbw"/><path class="cg_s3jb-r"/><path class="p5yhjj79m"/><path class="fqo4_xbmx"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:textalign-center-bulk" {...props}></Icon>
