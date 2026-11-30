<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/osmovobxr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="osmovobxr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:window-close" {...props}></Icon>
