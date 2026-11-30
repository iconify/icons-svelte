<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rtdo7j1to.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rtdo7j1to"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:platformio-logo-filled" {...props}></Icon>
