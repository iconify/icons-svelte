<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ifj0i-lcy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ifj0i-lcy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:firefox-browser-logo-filled" {...props}></Icon>
