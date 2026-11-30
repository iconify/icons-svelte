<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k0xor1bnl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="k0xor1bnl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:eleventy-logo-filled" {...props}></Icon>
