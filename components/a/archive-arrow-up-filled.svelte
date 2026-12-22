<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cfwpqsuid.css';
import '../../css/q/qoun3rzlt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="cfwpqsuid"/><path class="qoun3rzlt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:archive-arrow-up-filled" {...props}></Icon>
