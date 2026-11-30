<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tpb9yx2vx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tpb9yx2vx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:leaflet-logo" {...props}></Icon>
