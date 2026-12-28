<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gdb4habuw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gdb4habuw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:current-direct" {...props}></Icon>
