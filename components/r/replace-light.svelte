<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bti7vdyfa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="bti7vdyfa"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:replace-light" {...props}></Icon>
