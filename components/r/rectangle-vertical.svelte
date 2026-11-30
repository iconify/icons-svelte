<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wl8jz2-2z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wl8jz2-2z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:rectangle-vertical" {...props}></Icon>
