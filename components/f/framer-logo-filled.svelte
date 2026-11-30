<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/idiv_sboz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="idiv_sboz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:framer-logo-filled" {...props}></Icon>
