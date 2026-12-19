<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kjscfrb0a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kjscfrb0a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-square-letter-s" {...props}></Icon>
