<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rfz9cjb4s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rfz9cjb4s"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:circle-speed-lines-filled" {...props}></Icon>
