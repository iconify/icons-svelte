<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/res5u2brc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="res5u2brc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:conifer-tree-and-tag" {...props}></Icon>
