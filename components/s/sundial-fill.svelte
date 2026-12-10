<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jphqdfj5r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="jphqdfj5r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:sundial-fill" {...props}></Icon>
