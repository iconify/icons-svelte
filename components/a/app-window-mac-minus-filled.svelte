<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/awwt55bru.css';
import '../../css/m/mhso12ngf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="awwt55bru"/><path class="mhso12ngf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:app-window-mac-minus-filled" {...props}></Icon>
