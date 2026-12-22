<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lndwa9b9o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lndwa9b9o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:send-horizontal-filled" {...props}></Icon>
