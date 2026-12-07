<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rczxry22r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="rczxry22r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:flush-left-text" {...props}></Icon>
