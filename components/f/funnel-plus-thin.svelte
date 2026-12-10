<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/r7pqp1bfc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="r7pqp1bfc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:funnel-plus-thin" {...props}></Icon>
