<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/szsgcsb9i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="szsgcsb9i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:user-magnifying-glass-bold" {...props}></Icon>
