<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/luy3mwbwa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="luy3mwbwa"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:code-climate-logo-filled" {...props}></Icon>
