<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pu7mzmbge.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="pu7mzmbge"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:bowl-chopsticks-filled" {...props}></Icon>
