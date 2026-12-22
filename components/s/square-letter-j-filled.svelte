<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a0f44mm-m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="a0f44mm-m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:square-letter-j-filled" {...props}></Icon>
