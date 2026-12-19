<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fvaai_76q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fvaai_76q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-square-letter-w" {...props}></Icon>
