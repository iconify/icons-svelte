<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nnio_lb-u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nnio_lb-u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:user-round-stethoscope-filled" {...props}></Icon>
