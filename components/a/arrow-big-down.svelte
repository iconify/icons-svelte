<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vknskwb9u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vknskwb9u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-bauhaus:arrow-big-down" {...props}></Icon>
