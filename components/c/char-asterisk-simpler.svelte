<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/txf796byr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="txf796byr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-asterisk-simpler" {...props}></Icon>
