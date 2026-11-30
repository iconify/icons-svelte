<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/arba93w8h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="arba93w8h"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:qdrant-logo-filled" {...props}></Icon>
