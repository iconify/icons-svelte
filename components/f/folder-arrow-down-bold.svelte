<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fag-5_bsb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="fag-5_bsb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:folder-arrow-down-bold" {...props}></Icon>
