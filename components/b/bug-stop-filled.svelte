<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/r2u1bfbdm.css';
import '../../css/a/avzylcczz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="r2u1bfbdm"/><path class="avzylcczz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:bug-stop-filled" {...props}></Icon>
