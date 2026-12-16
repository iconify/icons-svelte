<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c73sc9fpf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="c73sc9fpf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:scan-qr-code-gloss" {...props}></Icon>
