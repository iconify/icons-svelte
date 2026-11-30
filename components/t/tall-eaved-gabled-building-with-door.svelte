<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gsqn0sbzu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="gsqn0sbzu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:tall-eaved-gabled-building-with-door" {...props}></Icon>
