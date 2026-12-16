<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/ssy3y7bqd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="ssy3y7bqd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:sewage-pipe-cross-section" {...props}></Icon>
