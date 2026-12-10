<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a45r-ubcm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="a45r-ubcm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:replace" {...props}></Icon>
