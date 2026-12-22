<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tbg_06b7k.css';
import '../../css/v/vnch8rb9b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="tbg_06b7k"/><path class="vnch8rb9b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:party-popper-filled" {...props}></Icon>
