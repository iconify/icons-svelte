<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/g/gfx5g96tn.css';
import '../../css/x/xwu1u3b9r.css';
import '../../css/n/nipyd_was.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="gfx5g96tn"/><path class="xwu1u3b9r"/><path class="nipyd_was"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:music-dashboard-bulk" {...props}></Icon>
