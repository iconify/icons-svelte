<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tuwe-13rj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tuwe-13rj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:space" {...props}></Icon>
