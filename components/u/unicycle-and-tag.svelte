<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/afw2i__ol.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="afw2i__ol"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:unicycle-and-tag" {...props}></Icon>
