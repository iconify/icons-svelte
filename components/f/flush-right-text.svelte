<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fulp4bbux.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="fulp4bbux"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:flush-right-text" {...props}></Icon>
