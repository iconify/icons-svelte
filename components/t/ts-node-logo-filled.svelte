<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s6rdtcb8x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="s6rdtcb8x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:ts-node-logo-filled" {...props}></Icon>
