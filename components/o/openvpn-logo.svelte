<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nlrhjibkl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nlrhjibkl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:openvpn-logo" {...props}></Icon>
