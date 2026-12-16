<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i1gs3rtfm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="i1gs3rtfm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:nauseous-face-in-circle" {...props}></Icon>
