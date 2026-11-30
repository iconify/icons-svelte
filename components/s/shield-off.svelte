<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/s/sxs-rfblv.css';
import '../../css/l/lgoprtc4n.css';
import '../../css/j/jlhqlxbcs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="sxs-rfblv"/><path class="lgoprtc4n"/><path class="jlhqlxbcs"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:shield-off" {...props}></Icon>
