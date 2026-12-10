<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cs_snpz-n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="cs_snpz-n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:coffee-cup-takeaway" {...props}></Icon>
