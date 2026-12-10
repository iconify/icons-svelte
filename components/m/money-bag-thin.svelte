<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/ssffvp7nm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="ssffvp7nm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:money-bag-thin" {...props}></Icon>
