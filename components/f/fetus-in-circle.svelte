<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/u_qt1sbhu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="u_qt1sbhu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:fetus-in-circle" {...props}></Icon>
