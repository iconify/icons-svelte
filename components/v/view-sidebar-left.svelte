<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/ukns0zb0h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ukns0zb0h"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="hugeicons:view-sidebar-left" {...props}></Icon>
