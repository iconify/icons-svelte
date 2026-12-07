<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y7as_jc5c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="y7as_jc5c"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:pencil-beside-pen" {...props}></Icon>
