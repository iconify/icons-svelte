<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nv-mm3d0s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nv-mm3d0s"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:playcanvas-logo" {...props}></Icon>
