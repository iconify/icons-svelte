<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lib9c8mtf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="lib9c8mtf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:guitar-electric-fill" {...props}></Icon>
