<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/ba4ffz3dh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ba4ffz3dh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:google-gemini-logo" {...props}></Icon>
