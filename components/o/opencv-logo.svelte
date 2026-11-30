<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/v74d1rb1r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="v74d1rb1r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:opencv-logo" {...props}></Icon>
