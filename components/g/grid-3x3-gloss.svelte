<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y0e3z5bxu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="y0e3z5bxu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:grid-3x3-gloss" {...props}></Icon>
