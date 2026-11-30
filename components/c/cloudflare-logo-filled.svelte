<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nu73bc02z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nu73bc02z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:cloudflare-logo-filled" {...props}></Icon>
