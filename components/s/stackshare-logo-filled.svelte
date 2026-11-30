<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tm-0ejvrz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tm-0ejvrz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:stackshare-logo-filled" {...props}></Icon>
