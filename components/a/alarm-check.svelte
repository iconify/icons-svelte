<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fgwpx-n-w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="fgwpx-n-w"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:alarm-check" {...props}></Icon>
