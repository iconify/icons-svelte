<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tb-yl2bej.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="tb-yl2bej"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:heart-slash-thin" {...props}></Icon>
