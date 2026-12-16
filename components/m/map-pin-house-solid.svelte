<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vrey3-8ty.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vrey3-8ty"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:map-pin-house-solid" {...props}></Icon>
