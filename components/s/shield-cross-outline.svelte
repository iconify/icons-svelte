<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/f/f7i3beb_b.css';
import '../../css/r/rri_qgbnb.css';
import '../../css/z/znimclqvh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="f7i3beb_b"/><path class="rri_qgbnb"/><path class="znimclqvh"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:shield-cross-outline" {...props}></Icon>
