<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kow05o-3e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kow05o-3e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:convex-logo-filled" {...props}></Icon>
