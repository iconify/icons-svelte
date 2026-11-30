<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/r6y4l0x8h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="r6y4l0x8h"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:uptime-kuma-logo" {...props}></Icon>
