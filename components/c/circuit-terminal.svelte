<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o4a7rsmyn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o4a7rsmyn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:circuit-terminal" {...props}></Icon>
