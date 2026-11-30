<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x7d-s03ey.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="x7d-s03ey"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:scalene-triangle" {...props}></Icon>
