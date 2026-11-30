<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dhf9c6bvh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dhf9c6bvh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:distrobox-logo" {...props}></Icon>
