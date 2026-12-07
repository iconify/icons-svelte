<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bvidl9b2p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="bvidl9b2p"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:book" {...props}></Icon>
