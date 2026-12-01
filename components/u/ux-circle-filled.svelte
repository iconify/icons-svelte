<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/ph1s8mlqw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ph1s8mlqw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:ux-circle-filled" {...props}></Icon>
