<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/znabg-boo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="znabg-boo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:pixel-3" {...props}></Icon>
