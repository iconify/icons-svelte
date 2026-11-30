<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/o/ouk7u2z-b.css';
import '../../css/j/jftc9fpkx.css';
import '../../css/w/wlk7cymyb.css';
import '../../css/y/yh3pvrblm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ouk7u2z-b"/><path class="jftc9fpkx"/><path class="wlk7cymyb"/><path class="jftc9fpkx"/><path class="yh3pvrblm"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:group-duotone" {...props}></Icon>
