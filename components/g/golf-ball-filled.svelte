<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uko3ar4td.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="uko3ar4td"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:golf-ball-filled" {...props}></Icon>
