<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/w12frby-t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="w12frby-t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-right-round-bracket" {...props}></Icon>
