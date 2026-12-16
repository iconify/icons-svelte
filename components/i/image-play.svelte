<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/o/oo-y7iwpm.css';
import '../../css/s/sy7kpcbuo.css';
import '../../css/h/h97q2qb0d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="oo-y7iwpm"/><path class="sy7kpcbuo wm-a"/><path class="h97q2qb0d wm-s"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:image-play" {...props}></Icon>
