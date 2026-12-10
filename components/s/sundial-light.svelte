<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s60zj56bc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="s60zj56bc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:sundial-light" {...props}></Icon>
