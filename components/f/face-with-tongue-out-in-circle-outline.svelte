<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yy-pfwi4m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="yy-pfwi4m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:face-with-tongue-out-in-circle-outline" {...props}></Icon>
