<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/z7ym7yo4m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="z7ym7yo4m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:folder-x-light" {...props}></Icon>
