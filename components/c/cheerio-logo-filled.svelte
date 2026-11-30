<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mwk_w4nny.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mwk_w4nny"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:cheerio-logo-filled" {...props}></Icon>
