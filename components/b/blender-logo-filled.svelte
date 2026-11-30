<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j8ion_r7n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="j8ion_r7n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:blender-logo-filled" {...props}></Icon>
