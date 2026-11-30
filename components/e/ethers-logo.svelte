<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g6f37-bhn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="g6f37-bhn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:ethers-logo" {...props}></Icon>
