<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kn-ta000a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kn-ta000a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:chess-pawn" {...props}></Icon>
