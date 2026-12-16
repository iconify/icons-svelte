<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nd94-5eua.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nd94-5eua"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:chess-queen-off-solid" {...props}></Icon>
