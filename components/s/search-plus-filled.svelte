<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xv3e-4ber.css';
import '../../css/j/j1u60nbth.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xv3e-4ber"/><path class="j1u60nbth"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:search-plus-filled" {...props}></Icon>
