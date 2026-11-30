<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bm-ys74vs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bm-ys74vs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:typer-logo" {...props}></Icon>
