<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y_g64xb6l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="y_g64xb6l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:star-in-circle" {...props}></Icon>
