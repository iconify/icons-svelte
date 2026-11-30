<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/isl3d6blp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="isl3d6blp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:kong-logo" {...props}></Icon>
