<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/px6j9gbte.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="px6j9gbte"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:user-pencil-bold" {...props}></Icon>
