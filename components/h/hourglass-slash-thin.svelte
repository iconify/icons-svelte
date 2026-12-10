<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j_nr0nb4d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="j_nr0nb4d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:hourglass-slash-thin" {...props}></Icon>
