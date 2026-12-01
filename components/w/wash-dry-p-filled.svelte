<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lg5x0gbnf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lg5x0gbnf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:wash-dry-p-filled" {...props}></Icon>
