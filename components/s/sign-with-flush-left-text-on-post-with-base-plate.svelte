<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x4on7mnsi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="x4on7mnsi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:sign-with-flush-left-text-on-post-with-base-plate" {...props}></Icon>
