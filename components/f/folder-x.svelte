<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/shqw4zbcq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="shqw4zbcq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:folder-x" {...props}></Icon>
