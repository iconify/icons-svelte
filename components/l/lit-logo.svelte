<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wne2wwbln.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wne2wwbln"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:lit-logo" {...props}></Icon>
