<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h8v3yt7ph.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="h8v3yt7ph"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:arrow-big-right-solid" {...props}></Icon>
