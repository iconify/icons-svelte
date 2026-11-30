<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g-uxktb5z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="g-uxktb5z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:webstorm-logo-filled" {...props}></Icon>
