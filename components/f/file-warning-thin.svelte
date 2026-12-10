<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wln1sybas.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="wln1sybas"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:file-warning-thin" {...props}></Icon>
