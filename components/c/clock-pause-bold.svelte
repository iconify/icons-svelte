<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p2fpdxi9o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="p2fpdxi9o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:clock-pause-bold" {...props}></Icon>
