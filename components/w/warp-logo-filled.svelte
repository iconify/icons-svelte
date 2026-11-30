<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/w3gdl8bru.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="w3gdl8bru"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:warp-logo-filled" {...props}></Icon>
