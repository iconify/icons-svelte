<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f2net1-ay.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="f2net1-ay"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:lens-convex" {...props}></Icon>
