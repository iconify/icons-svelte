<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nxyzy6kgh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="nxyzy6kgh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:mountain-snow-filled" {...props}></Icon>
