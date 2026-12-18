<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o1j06vx7c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o1j06vx7c"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:behance" {...props}></Icon>
