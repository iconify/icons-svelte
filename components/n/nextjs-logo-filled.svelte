<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d54rynshk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="d54rynshk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:nextjs-logo-filled" {...props}></Icon>
