<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sl7a3kbwj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sl7a3kbwj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:folder-closed-gloss" {...props}></Icon>
