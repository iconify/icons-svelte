<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d3h2x0eps.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="d3h2x0eps"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:flask-round-solid" {...props}></Icon>
