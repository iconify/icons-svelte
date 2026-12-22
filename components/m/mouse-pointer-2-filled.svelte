<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pev-_ybop.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pev-_ybop"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:mouse-pointer-2-filled" {...props}></Icon>
