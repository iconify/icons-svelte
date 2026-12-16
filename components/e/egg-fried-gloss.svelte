<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c6xip1blo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="c6xip1blo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:egg-fried-gloss" {...props}></Icon>
