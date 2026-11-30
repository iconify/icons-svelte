<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/ndi3subhr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ndi3subhr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:sublime-text-logo-filled" {...props}></Icon>
