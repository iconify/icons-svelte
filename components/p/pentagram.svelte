<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yatihn92n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="yatihn92n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:pentagram" {...props}></Icon>
