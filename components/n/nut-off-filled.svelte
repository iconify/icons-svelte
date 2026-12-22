<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g0i02ub4c.css';
import '../../css/y/ylrsvtbio.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="g0i02ub4c"/><path class="ylrsvtbio"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:nut-off-filled" {...props}></Icon>
