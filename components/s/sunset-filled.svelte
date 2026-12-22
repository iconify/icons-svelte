<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/ewu515lpx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ewu515lpx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:sunset-filled" {...props}></Icon>
