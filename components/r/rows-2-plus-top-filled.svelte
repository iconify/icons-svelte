<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/te7df1bse.css';
import '../../css/z/z-0200b-u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="te7df1bse"/><path class="z-0200b-u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:rows-2-plus-top-filled" {...props}></Icon>
