<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/ksy67db9a.css';
import '../../css/r/rm5nr-iej.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ksy67db9a"/><path class="rm5nr-iej"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:square-arrow-right-enter-filled" {...props}></Icon>
