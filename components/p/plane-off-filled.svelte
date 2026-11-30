<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/ncnl3srru.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ncnl3srru"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:plane-off-filled" {...props}></Icon>
