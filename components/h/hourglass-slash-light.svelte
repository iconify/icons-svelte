<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s35n0tb9q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="s35n0tb9q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:hourglass-slash-light" {...props}></Icon>
