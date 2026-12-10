<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/llq3qac1w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="llq3qac1w"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:spell-check-bold" {...props}></Icon>
