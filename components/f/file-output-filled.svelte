<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wqvt-8b-n.css';
import '../../css/p/p4y7o9-wg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wqvt-8b-n"/><path class="p4y7o9-wg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:file-output-filled" {...props}></Icon>
