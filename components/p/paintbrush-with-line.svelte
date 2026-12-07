<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c6uqglbdq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="c6uqglbdq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:paintbrush-with-line" {...props}></Icon>
