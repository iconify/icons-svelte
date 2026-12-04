<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/ll-1r0ssg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ll-1r0ssg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:imhex" {...props}></Icon>
