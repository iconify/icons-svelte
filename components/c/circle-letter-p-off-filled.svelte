<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q-vzrc49l.css';
import '../../css/k/kl_pzibwv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="q-vzrc49l"/><path clip-rule="evenodd" class="kl_pzibwv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:circle-letter-p-off-filled" {...props}></Icon>
