<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/isq6h3bvn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="isq6h3bvn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:postcard-gloss" {...props}></Icon>
