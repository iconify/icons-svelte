<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y9002xbdr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="y9002xbdr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:checkmarx-logo-filled" {...props}></Icon>
