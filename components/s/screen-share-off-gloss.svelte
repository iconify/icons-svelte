<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dx2-mibza.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dx2-mibza"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:screen-share-off-gloss" {...props}></Icon>
