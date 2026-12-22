<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p0vlxdb4b.css';
import '../../css/c/co2zcgbzq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="p0vlxdb4b"/><path clip-rule="evenodd" class="co2zcgbzq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:chess-queen-filled" {...props}></Icon>
