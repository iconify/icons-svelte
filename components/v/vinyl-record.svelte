<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nxf7ol1-y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="nxf7ol1-y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:vinyl-record" {...props}></Icon>
