<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fen1fbbst.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="fen1fbbst"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:file-user-light" {...props}></Icon>
