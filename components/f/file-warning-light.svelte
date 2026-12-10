<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/niy1fvvzf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="niy1fvvzf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:file-warning-light" {...props}></Icon>
