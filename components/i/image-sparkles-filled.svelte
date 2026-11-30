<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zduarrb-n.css';
import '../../css/i/ieo7dwo4b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="zduarrb-n"/><path class="ieo7dwo4b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:image-sparkles-filled" {...props}></Icon>
