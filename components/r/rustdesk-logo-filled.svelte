<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i27vg3bbp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i27vg3bbp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:rustdesk-logo-filled" {...props}></Icon>
