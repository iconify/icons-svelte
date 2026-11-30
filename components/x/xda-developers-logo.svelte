<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j6rb9nb2r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="j6rb9nb2r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:xda-developers-logo" {...props}></Icon>
