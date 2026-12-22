<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hcx2h9bdz.css';
import '../../css/x/x-fnnlbcj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hcx2h9bdz"/><path class="x-fnnlbcj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:file-input-filled" {...props}></Icon>
