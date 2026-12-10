<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gfwpcyvez.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="gfwpcyvez"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:tambourine-bold" {...props}></Icon>
