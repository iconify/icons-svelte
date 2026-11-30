<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qh1vncb4w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qh1vncb4w"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:numba-logo-filled" {...props}></Icon>
