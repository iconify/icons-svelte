<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n1mt82g7c.css';
import '../../css/g/gcar1gbie.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="n1mt82g7c"/><path class="gcar1gbie"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:pen-tool-filled" {...props}></Icon>
