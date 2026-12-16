<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fp7v60b2x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="fp7v60b2x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:circle-a" {...props}></Icon>
