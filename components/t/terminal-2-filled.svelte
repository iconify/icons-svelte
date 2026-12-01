<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/prcpvm0vf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="prcpvm0vf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:terminal-2-filled" {...props}></Icon>
