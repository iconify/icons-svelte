<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/w9x6f9p9d.css';
import '../../css/a/avzylcczz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="w9x6f9p9d"/><path class="avzylcczz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:bug-stop-filled" {...props}></Icon>
