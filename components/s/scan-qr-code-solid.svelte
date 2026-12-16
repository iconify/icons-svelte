<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bi673cb-h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bi673cb-h"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:scan-qr-code-solid" {...props}></Icon>
