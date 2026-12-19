<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xuh5ste6w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xuh5ste6w"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:muscle-bicep" {...props}></Icon>
