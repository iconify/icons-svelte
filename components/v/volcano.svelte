<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/awynv3b7x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="awynv3b7x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:volcano" {...props}></Icon>
