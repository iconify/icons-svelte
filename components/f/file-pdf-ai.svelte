<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ix2od4b_r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ix2od4b_r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:file-pdf-ai" {...props}></Icon>
