<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j76-udbox.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="j76-udbox"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:x-octagon-thin" {...props}></Icon>
