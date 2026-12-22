<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p2r6wxb8i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="p2r6wxb8i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:egg-crack-filled" {...props}></Icon>
