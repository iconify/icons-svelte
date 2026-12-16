<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/w6fayubej.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="w6fayubej"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:folder-code-gloss" {...props}></Icon>
