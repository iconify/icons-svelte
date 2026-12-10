<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tquy9l3he.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="tquy9l3he"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:file-warning-bold" {...props}></Icon>
