<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f0u4pt31w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="f0u4pt31w"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:reason-logo-filled" {...props}></Icon>
