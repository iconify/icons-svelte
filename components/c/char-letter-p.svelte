<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cgi5ttbrp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cgi5ttbrp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-letter-p" {...props}></Icon>
