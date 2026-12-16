<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uuo68fbbm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="uuo68fbbm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:anguished-face-in-circle" {...props}></Icon>
