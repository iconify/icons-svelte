<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bi8ekvb8x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":98.9,"height":144};
const content = `<path clip-rule="evenodd" class="bi8ekvb8x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:typesafe-ai-light" {...props}></Icon>
