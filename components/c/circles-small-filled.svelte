<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/winswachv.css';
import '../../css/d/dv-8u_pru.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="winswachv"/><path class="dv-8u_pru"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:circles-small-filled" {...props}></Icon>
