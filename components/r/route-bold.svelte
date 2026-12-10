<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i5yb50k-z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="i5yb50k-z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:route-bold" {...props}></Icon>
