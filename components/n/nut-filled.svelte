<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n7_9y7bxt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="n7_9y7bxt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:nut-filled" {...props}></Icon>
