<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q3td4qdsi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="q3td4qdsi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:scalene-triangle-outline" {...props}></Icon>
