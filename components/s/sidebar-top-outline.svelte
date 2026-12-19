<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/i/i3qigib_v.css';
import '../../css/l/lsbyrbcyh.css';
import '../../css/x/xvmsayuoz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="i3qigib_v"/><path class="lsbyrbcyh"/><path class="xvmsayuoz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:sidebar-top-outline" {...props}></Icon>
