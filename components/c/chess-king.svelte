<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/ydtvu0rmy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ydtvu0rmy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:chess-king" {...props}></Icon>
