<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wab6jfbfx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="wab6jfbfx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:file-user-thin" {...props}></Icon>
