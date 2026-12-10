<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p551zib2y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="p551zib2y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:clipboard-x-bold" {...props}></Icon>
