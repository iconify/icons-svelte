<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y7x5t3bfv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="y7x5t3bfv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:device-screen-filled" {...props}></Icon>
