<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dgb33d9hk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dgb33d9hk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:qubes-os-logo-filled" {...props}></Icon>
