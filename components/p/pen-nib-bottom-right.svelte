<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/ey03h985l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="ey03h985l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:pen-nib-bottom-right" {...props}></Icon>
