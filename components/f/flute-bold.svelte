<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/etznpfbtp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="etznpfbtp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:flute-bold" {...props}></Icon>
