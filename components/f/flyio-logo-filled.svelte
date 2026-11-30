<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uphn-vb9h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uphn-vb9h"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:flyio-logo-filled" {...props}></Icon>
