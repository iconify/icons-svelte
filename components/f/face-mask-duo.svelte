<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/d/d5cj46yoc.css';
import '../../css/v/vz9cn8ayh.css';
import '../../css/n/njqwu2ymy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="d5cj46yoc"/><path class="vz9cn8ayh"/><path class="njqwu2ymy"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:face-mask-duo" {...props}></Icon>
