<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uzioc8aoo.css';
import '../../css/n/nm3oxdpps.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="uzioc8aoo"/><path class="nm3oxdpps"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:trash-leaf-filled" {...props}></Icon>
