<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e80dyjeth.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e80dyjeth primary"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:vercel-duotone" {...props}></Icon>
