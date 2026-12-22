<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zv5kwkjgt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="zv5kwkjgt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:app-window-filled" {...props}></Icon>
