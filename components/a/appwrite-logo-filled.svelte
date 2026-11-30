<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i3b9s0-kq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i3b9s0-kq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:appwrite-logo-filled" {...props}></Icon>
