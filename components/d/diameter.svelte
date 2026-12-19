<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/epv9ezscr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="epv9ezscr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:diameter" {...props}></Icon>
