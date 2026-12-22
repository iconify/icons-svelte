<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mscisxwkl.css';
import '../../css/p/peae63yqe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="mscisxwkl"/><path class="peae63yqe"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:folder-clock-filled" {...props}></Icon>
