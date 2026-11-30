<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lonv6mbjj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lonv6mbjj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:anthropic-logo-filled" {...props}></Icon>
