<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cblfj7bft.css';
import '../../css/q/q3c6vq0bm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cblfj7bft"/><path class="q3c6vq0bm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:square-arrow-right-exit-filled" {...props}></Icon>
