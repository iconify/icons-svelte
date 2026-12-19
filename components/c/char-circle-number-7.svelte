<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l1ynn1beb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="l1ynn1beb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-circle-number-7" {...props}></Icon>
