<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cmup8ub1v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="cmup8ub1v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:woozy-face-in-circle" {...props}></Icon>
