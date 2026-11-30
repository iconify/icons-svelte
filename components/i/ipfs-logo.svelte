<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/np5oo6bvi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="np5oo6bvi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:ipfs-logo" {...props}></Icon>
