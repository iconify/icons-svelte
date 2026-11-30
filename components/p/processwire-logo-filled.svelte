<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mbmt_p0yd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mbmt_p0yd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:processwire-logo-filled" {...props}></Icon>
