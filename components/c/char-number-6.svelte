<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g6y96z1lc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="g6y96z1lc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-number-6" {...props}></Icon>
