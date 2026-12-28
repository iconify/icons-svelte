<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/br2canseg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="br2canseg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:leather-off-filled" {...props}></Icon>
