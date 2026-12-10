<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zrzqfnlgu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="zrzqfnlgu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:map-pin-x-thin" {...props}></Icon>
