<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jmjpbj5eo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="jmjpbj5eo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:anguished-face-in-circle-outline" {...props}></Icon>
