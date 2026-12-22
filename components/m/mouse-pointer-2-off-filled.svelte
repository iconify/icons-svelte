<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/w19nq1btp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="w19nq1btp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:mouse-pointer-2-off-filled" {...props}></Icon>
