<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/toqka51bx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="toqka51bx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:trowel-filled" {...props}></Icon>
