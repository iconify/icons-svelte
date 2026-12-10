<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mmqy3f1xk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="mmqy3f1xk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:map-pin-star-bold" {...props}></Icon>
