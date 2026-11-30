<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zp6r0uiye.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zp6r0uiye"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:alacritty-logo-filled" {...props}></Icon>
