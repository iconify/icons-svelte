<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zb7fi0ycp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zb7fi0ycp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:appimage-logo-filled" {...props}></Icon>
