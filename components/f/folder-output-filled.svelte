<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fudmh1otq.css';
import '../../css/r/rk_f9lnsv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fudmh1otq"/><path class="rk_f9lnsv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:folder-output-filled" {...props}></Icon>
