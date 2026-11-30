<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sdi_boe4k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sdi_boe4k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:xyflow-logo" {...props}></Icon>
