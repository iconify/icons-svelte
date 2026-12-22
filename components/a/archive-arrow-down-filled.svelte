<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gd1k4rbqr.css';
import '../../css/h/h8o_l4bqk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="gd1k4rbqr"/><path class="h8o_l4bqk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:archive-arrow-down-filled" {...props}></Icon>
