<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/io2xnjkzo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="io2xnjkzo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:bookmark-simple-x-bold" {...props}></Icon>
