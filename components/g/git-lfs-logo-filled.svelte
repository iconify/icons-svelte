<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/ceg1yfbyo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ceg1yfbyo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:git-lfs-logo-filled" {...props}></Icon>
