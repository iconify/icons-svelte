<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e1tzyw-ne.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e1tzyw-ne"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-image-big-plus" {...props}></Icon>
