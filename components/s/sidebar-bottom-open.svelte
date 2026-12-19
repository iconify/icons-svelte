<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/szol6ibaj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="szol6ibaj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:sidebar-bottom-open" {...props}></Icon>
