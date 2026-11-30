<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/peb-3bc7m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="peb-3bc7m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:remix-logo" {...props}></Icon>
