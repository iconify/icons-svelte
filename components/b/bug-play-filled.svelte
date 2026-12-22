<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/ch252ccqw.css';
import '../../css/u/u8_bdypqi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ch252ccqw"/><path class="u8_bdypqi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:bug-play-filled" {...props}></Icon>
