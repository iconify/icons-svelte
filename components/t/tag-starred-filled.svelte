<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qk833kbox.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qk833kbox"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:tag-starred-filled" {...props}></Icon>
