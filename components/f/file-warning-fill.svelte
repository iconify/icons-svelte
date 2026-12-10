<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/ai028tbda.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="ai028tbda"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:file-warning-fill" {...props}></Icon>
