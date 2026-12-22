<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qwbq8j6lx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qwbq8j6lx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:eighth-notes-filled" {...props}></Icon>
