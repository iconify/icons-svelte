<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y4o_8fb5q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="y4o_8fb5q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:square-text-align-bottom-center-filled" {...props}></Icon>
