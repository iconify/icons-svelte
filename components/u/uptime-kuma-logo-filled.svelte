<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oz0221b_o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="oz0221b_o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:uptime-kuma-logo-filled" {...props}></Icon>
