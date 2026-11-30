<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rquyktb5o.css';
import '../../css/q/qe61bp5wb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rquyktb5o"/><path class="qe61bp5wb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:columns-2-plus-left-filled" {...props}></Icon>
