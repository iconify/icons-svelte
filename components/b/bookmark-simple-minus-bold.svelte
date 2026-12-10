<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lgdt7izhc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="lgdt7izhc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:bookmark-simple-minus-bold" {...props}></Icon>
