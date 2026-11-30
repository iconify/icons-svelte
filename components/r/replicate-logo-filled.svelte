<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bgnfxzb9t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bgnfxzb9t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:replicate-logo-filled" {...props}></Icon>
