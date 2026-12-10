<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/b0et5m22f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="b0et5m22f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:clipboard-plus-fill" {...props}></Icon>
