<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/aqo779bzy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="aqo779bzy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:gift-card" {...props}></Icon>
