<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yduk1c4ai.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yduk1c4ai"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:circuit-fuse" {...props}></Icon>
