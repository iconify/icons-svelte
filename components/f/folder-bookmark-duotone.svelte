<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/k/ki-1m4b1n.css';
import '../../css/s/s-tz45bfz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ki-1m4b1n"/><path class="s-tz45bfz"/><path class="ki-1m4b1n"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:folder-bookmark-duotone" {...props}></Icon>
