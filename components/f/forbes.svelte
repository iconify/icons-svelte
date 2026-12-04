<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/ra-4k1bxl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":200,"height":54};
const content = `<path class="ra-4k1bxl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:forbes" {...props}></Icon>
