<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rl5i74bsj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="rl5i74bsj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:x-octagon-fill" {...props}></Icon>
