<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jsj1a8b4l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jsj1a8b4l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:bold" {...props}></Icon>
