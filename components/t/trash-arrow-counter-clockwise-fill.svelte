<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x_v43ebit.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="x_v43ebit"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:trash-arrow-counter-clockwise-fill" {...props}></Icon>
