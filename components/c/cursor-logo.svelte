<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i6_fz5bri.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i6_fz5bri"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:cursor-logo" {...props}></Icon>
