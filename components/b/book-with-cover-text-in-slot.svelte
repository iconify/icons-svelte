<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/ki5v5ebgw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="ki5v5ebgw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:book-with-cover-text-in-slot" {...props}></Icon>
