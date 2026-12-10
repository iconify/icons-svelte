<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/r0i6b7pjg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="r0i6b7pjg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:file-clock-light" {...props}></Icon>
