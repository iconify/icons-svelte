<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/onr4l8b4u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="onr4l8b4u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-bauhaus:arrow-big-left" {...props}></Icon>
