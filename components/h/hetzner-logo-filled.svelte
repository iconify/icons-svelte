<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vnjhcn_ov.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vnjhcn_ov"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:hetzner-logo-filled" {...props}></Icon>
