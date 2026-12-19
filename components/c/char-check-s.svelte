<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p2x906bqv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="p2x906bqv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-check-s" {...props}></Icon>
