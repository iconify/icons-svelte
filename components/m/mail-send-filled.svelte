<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/t7hd8878l.css';
import '../../css/a/a0ocrlbvc.css';
import '../../css/z/zc_h-6bbl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="t7hd8878l"/><path class="a0ocrlbvc"/><path class="zc_h-6bbl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:mail-send-filled" {...props}></Icon>
