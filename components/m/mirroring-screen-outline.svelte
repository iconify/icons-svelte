<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/c/c386cobzn.css';
import '../../css/g/g07s71eop.css';
import '../../css/x/xbij6_b1z.css';
import '../../css/g/gkija1baz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="c386cobzn"/><path class="g07s71eop"/><path class="xbij6_b1z"/><path class="gkija1baz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:mirroring-screen-outline" {...props}></Icon>
