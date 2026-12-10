<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jra7j7b8m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="jra7j7b8m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:waterfall" {...props}></Icon>
