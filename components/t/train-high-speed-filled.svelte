<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oxw12d7_p.css';
import '../../css/x/xmv672o5e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="oxw12d7_p"/><path class="xmv672o5e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:train-high-speed-filled" {...props}></Icon>
