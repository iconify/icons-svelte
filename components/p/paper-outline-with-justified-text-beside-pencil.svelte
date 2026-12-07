<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wt6p-jcez.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="wt6p-jcez"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:paper-outline-with-justified-text-beside-pencil" {...props}></Icon>
