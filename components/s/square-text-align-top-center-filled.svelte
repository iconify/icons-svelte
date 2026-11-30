<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vaz6pua7e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="vaz6pua7e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:square-text-align-top-center-filled" {...props}></Icon>
