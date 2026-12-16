<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yj0p8yb3c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yj0p8yb3c"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:folder-heart-solid" {...props}></Icon>
