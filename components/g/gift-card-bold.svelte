<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g8_id1fgn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="g8_id1fgn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:gift-card-bold" {...props}></Icon>
