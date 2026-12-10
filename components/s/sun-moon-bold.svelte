<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pmh7xdwgj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="pmh7xdwgj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:sun-moon-bold" {...props}></Icon>
