<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/i_n_yebfr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i_n_yebfr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-circle-letter-v" {...props}></Icon>
