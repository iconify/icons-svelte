<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h88kicbkm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="h88kicbkm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:replit-logo-filled" {...props}></Icon>
