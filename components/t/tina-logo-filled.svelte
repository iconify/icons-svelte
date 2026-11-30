<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h_7eh66ip.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="h_7eh66ip"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:tina-logo-filled" {...props}></Icon>
