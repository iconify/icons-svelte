<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/w0e_trb2h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="w0e_trb2h"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:flag-triangle-right" {...props}></Icon>
