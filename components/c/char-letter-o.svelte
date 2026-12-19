<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e_u08yteh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e_u08yteh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-letter-o" {...props}></Icon>
