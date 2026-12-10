<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e38_8acvb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="e38_8acvb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:mountain-thin" {...props}></Icon>
