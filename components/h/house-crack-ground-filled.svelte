<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kjmmp5e5y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="kjmmp5e5y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:house-crack-ground-filled" {...props}></Icon>
