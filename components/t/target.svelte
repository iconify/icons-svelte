<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d2r5wi0py.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="d2r5wi0py"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:target" {...props}></Icon>
