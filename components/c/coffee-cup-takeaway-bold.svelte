<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/ul5sm9_vv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="ul5sm9_vv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:coffee-cup-takeaway-bold" {...props}></Icon>
