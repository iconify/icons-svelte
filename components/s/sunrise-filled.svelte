<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p2md5u51f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="p2md5u51f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:sunrise-filled" {...props}></Icon>
