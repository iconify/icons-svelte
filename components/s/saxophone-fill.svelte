<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y4ceotrgf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="y4ceotrgf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:saxophone-fill" {...props}></Icon>
