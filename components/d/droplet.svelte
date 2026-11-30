<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p2zmeg6ya.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="p2zmeg6ya"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:droplet" {...props}></Icon>
