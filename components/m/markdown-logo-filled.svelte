<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xeyzal-wi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xeyzal-wi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:markdown-logo-filled" {...props}></Icon>
