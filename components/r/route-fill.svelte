<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j54h8mrjt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="j54h8mrjt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:route-fill" {...props}></Icon>
