<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qfix2cblg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qfix2cblg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-letter-u" {...props}></Icon>
