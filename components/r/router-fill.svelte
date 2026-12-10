<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uku-0kbpl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="uku-0kbpl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:router-fill" {...props}></Icon>
