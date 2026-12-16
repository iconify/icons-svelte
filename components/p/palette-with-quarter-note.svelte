<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e6cfsh4cn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="e6cfsh4cn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:palette-with-quarter-note" {...props}></Icon>
