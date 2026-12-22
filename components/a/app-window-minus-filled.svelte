<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/ng8pqtbyg.css';
import '../../css/m/mhso12ngf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="ng8pqtbyg"/><path class="mhso12ngf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:app-window-minus-filled" {...props}></Icon>
