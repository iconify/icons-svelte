<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gut2ozb0y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="gut2ozb0y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:clipboard-x-light" {...props}></Icon>
