<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/usp-d32lq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="usp-d32lq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:rectangle-horizontal-filled" {...props}></Icon>
