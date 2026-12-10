<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jmhorrzvl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="jmhorrzvl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:router-bold" {...props}></Icon>
