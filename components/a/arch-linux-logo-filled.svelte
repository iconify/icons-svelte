<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lwdspwltp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lwdspwltp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:arch-linux-logo-filled" {...props}></Icon>
