<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ics001w3p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="ics001w3p"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:briefcase-with-pencil" {...props}></Icon>
