<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sbflvkgkf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="sbflvkgkf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:arrows-clockwise-slash-thin" {...props}></Icon>
