<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/f/fxz3j3x0i.css';
import '../../css/x/x1oloprlz.css';
import '../../css/w/wehfy6qfo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="fxz3j3x0i"/><path class="x1oloprlz"/><path class="wehfy6qfo"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:cloud-notif-outline" {...props}></Icon>
