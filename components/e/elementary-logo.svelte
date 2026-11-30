<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tzr1a0tho.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="tzr1a0tho"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:elementary-logo" {...props}></Icon>
