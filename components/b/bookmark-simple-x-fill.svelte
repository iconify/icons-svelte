<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gqj0f6b6g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="gqj0f6b6g"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:bookmark-simple-x-fill" {...props}></Icon>
