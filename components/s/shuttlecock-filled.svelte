<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xej7ubc6q.css';
import '../../css/l/llhfdibpa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xej7ubc6q"/><path clip-rule="evenodd" class="llhfdibpa"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:shuttlecock-filled" {...props}></Icon>
