<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d-is4i0xy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="d-is4i0xy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:pretzel-solid" {...props}></Icon>
