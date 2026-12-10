<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a07u78fen.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="a07u78fen"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:user-pencil-light" {...props}></Icon>
