<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pfl33bpsf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":250,"height":88};
const content = `<path class="pfl33bpsf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:asics" {...props}></Icon>
