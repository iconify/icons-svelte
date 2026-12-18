<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pqgxm6b0k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pqgxm6b0k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:check-tick-square" {...props}></Icon>
