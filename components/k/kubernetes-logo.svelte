<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j71fdf5ry.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="j71fdf5ry"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:kubernetes-logo" {...props}></Icon>
