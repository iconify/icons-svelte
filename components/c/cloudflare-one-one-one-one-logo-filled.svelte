<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j7ru3sb_r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="j7ru3sb_r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:cloudflare-one-one-one-one-logo-filled" {...props}></Icon>
