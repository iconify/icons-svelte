<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gor7bgwpy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gor7bgwpy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:abstract-logo-filled" {...props}></Icon>
