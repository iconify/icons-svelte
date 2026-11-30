<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lloy_6xpt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lloy_6xpt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:coder-logo-filled" {...props}></Icon>
