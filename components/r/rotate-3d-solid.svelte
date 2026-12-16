<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wacb2dpny.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wacb2dpny"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:rotate-3d-solid" {...props}></Icon>
