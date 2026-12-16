<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lj-y0hbki.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="lj-y0hbki"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:calm-face-in-circle" {...props}></Icon>
