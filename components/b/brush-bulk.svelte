<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/w/wl3d7lbqg.css';
import '../../css/h/hk_6hf97b.css';
import '../../css/s/sph0aplqh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="wl3d7lbqg"/><path class="hk_6hf97b"/><path class="sph0aplqh"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:brush-bulk" {...props}></Icon>
