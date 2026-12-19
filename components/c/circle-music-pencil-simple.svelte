<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e9xyqvbqf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e9xyqvbqf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-music-pencil-simple" {...props}></Icon>
