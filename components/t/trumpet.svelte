<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bt8n9n0-x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="bt8n9n0-x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:trumpet" {...props}></Icon>
