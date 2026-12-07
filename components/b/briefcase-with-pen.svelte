<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bck48xbtl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="bck48xbtl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:briefcase-with-pen" {...props}></Icon>
