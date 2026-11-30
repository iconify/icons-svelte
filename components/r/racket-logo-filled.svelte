<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ifrho1qug.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ifrho1qug"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:racket-logo-filled" {...props}></Icon>
