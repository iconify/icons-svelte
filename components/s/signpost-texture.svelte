<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rstqajb9q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rstqajb9q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:signpost-texture" {...props}></Icon>
