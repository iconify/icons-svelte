<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/frpix1bha.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="frpix1bha"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:codefactor-logo" {...props}></Icon>
