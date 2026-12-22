<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hg_u039uv.css';
import '../../css/i/i3rhj_rsh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="hg_u039uv"/><path class="i3rhj_rsh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:hard-drive-download-filled" {...props}></Icon>
