<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x7x-0ab3h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="x7x-0ab3h"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:smartphone-filled" {...props}></Icon>
