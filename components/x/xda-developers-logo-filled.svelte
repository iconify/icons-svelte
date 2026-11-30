<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/va1g_ebkm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="va1g_ebkm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:xda-developers-logo-filled" {...props}></Icon>
