<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/ne_s9oxbj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="ne_s9oxbj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:x-octagon-light" {...props}></Icon>
