<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fne507a6i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="fne507a6i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:briefcase-with-pen-nib-bottom-right" {...props}></Icon>
